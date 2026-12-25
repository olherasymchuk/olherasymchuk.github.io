---
title: Автоматизований локальний переклад та дубляж відео (0$ бюджету)
categories: [Video, FFmpeg]
---
Зібрав конвеєр для перекладу та озвучки кількох англомовних відео українською (за потреби й іншою мовою) — без платних Text To Speech інструментів, відносно безкоштовно - за наявності відносно сучасного комп'ютера та вільного часу.

Спосіб не ідеальний - ви отримуєте одноголосий переклад із часто неправильними наголосами на словах, деякі репліки можуть бути трішки пришвидшені або ж обрізані на останньому слові. Втім, суть відео таким перекладом зрозуміти можливо.

Процес апробувався на декількох 45-хвилинних .mp4 відео про подорож Америкою на мотоциклі. Робота проводилась з такими інструментами:

- **Subtitle Edit** версії 5.6.0-beta3 з рушієм **Purfview's Faster-Whisper** (`large-v3-turbo`) — транскрибація в `english.srt`
- **Gemini** — переклад сегментів живою розмовною українською зі збереженням таймкодів
- **Python `edge-tts`** (`uk-UA-OstapNeural`) — генерація реплік у `.mp3`
- **FFmpeg / FFprobe** — аналіз тривалості, підгін темпу, склейка, мікс із оригіналом і м'які субтитри (`mov_text`) у фінальному `.mp4`
- **PowerShell** — нарізка, склейка та оркестрація всього процесу

Робоча директорія — `D:\VideoTranslate\`, де скрипти лежать у корені, а кожен епізод живе в своїй окремій директорії:

```text
D:\VideoTranslate\
├── split_srt.ps1
├── merge_srt.ps1
├── dub_uk.ps1
└── Назва серіалу - Episode 1\
    ├── Назва серіалу - Episode 1.mp4
    ├── english.srt
    ├── part_1.txt / part_2.txt / part_3.txt
    ├── part_1_uk.txt / part_2_uk.txt / part_3_uk.txt
    ├── ukrainian.srt
    ├── tts_uk_cache\   # кеш .mp3, щоб не перезавантажувати при перезапусках
    ├── tts_uk_parts\   # сегменти після підгону темпу
    ├── dub_uk.wav      # зведена українська доріжка
    └── Назва серіалу - Episode 1_uk.mp4
```

Створюємо папку епізоду (наприклад, `D:\VideoTranslate\Назва серіалу - Episode 5`), кладемо туди відео з такою ж назвою.

Далі відкриваємо відео в **Subtitle Edit** → **Video → Speech to text...**, обираємо *Purfview's Faster-Whisper*, модель `large-v3-turbo` (на вибір моделі ще впливає наявність і об'єм відеокарти, під Nvidia GeForce GTX 1660 Ti із шістьма гігабайтами оперативки Gemini порадила саме `large-v3-turbo`), мову `English`.

Запускаємо транскрибування, переглядаємо проміжний результат, за потреби вносимо зміни у певні репліки.
Результат зберігаємо як `english.srt` у папку епізоду.

Розбиваємо субтитри на три частини:

```powershell
cd D:\VideoTranslate
$ep = "D:\VideoTranslate\Назва серіалу - Episode 5"
.\split_srt.ps1 $ep
```

У новому чаті Gemini прикріплюємо `part_1.txt`, `part_2.txt`, `part_3.txt` і даємо промпт:

```text
Переклади ці SRT-субтитри українською. Це [опис відео у одному-двох рядках]. Зберігай [у цьому випадку живий, розмовний, трохи грубуватий чоловічий стиль оригіналу, сленг, іронію]; використовуй максимально лаконічні формулювання, щоб озвучка вкладалася в таймкоди.

Правила:
- Поверни результат у вигляді окремих файлів для завантаження з іменами part_1_uk.txt, part_2_uk.txt, part_3_uk.txt у такому ж форматі, що й вхідні (не виводь усе єдиним полотном у чат і не додавай зайвих коментарів чи пояснень).
- У кожному файлі збережи ті самі номери блоків, набори рядків і таймкоди (00:00:00,000 --> 00:00:00,000).
- Блоки, які містять лише ..., .., тире або іншу пунктуацію без слів, не залишай як ... — роби текст порожнім (або прибирай блок разом із номером і таймкодом, якщо це не ламає цілісність), щоб TTS не падав.
- Не додавай markdown-обгорток (```) всередині файлів — лише чистий SRT-текст.
- Тримай єдину термінологію серії (власні імена та назви не перекладай буквально, якщо вони вже усталені).
```

Перекладені файли кладемо в папку епізоду як `part_1_uk.txt`, `part_2_uk.txt`, `part_3_uk.txt`, після чого збираємо субтитри та запускаємо дубляж:

```powershell
.\merge_srt.ps1 $ep
.\dub_uk.ps1 -EpDir $ep
```

Скрипт відсікає порожні блоки й «голу» пунктуацію, тягне озвучку через `edge-tts` із кешем і ретраями, підганяє темп під вікно таймкоду (`-MaxTempo 1.75`), міксує з приглушеним оригіналом (`-OrigVol 0.15`, `-DubVol 1.05`) і зашиває м'які субтитри `mov_text` (українські та англійські, якщо є `english.srt`).

Після перевірки `*_uk.mp4` у VLC тимчасові `tts_uk_cache`, `tts_uk_parts` і `dub_uk.wav` можна видалити.

### Скрипти в `D:\VideoTranslate\`

`split_srt.ps1`:

```powershell
[CmdletBinding()]
param([Parameter(Mandatory)][string]$EpDir)

$ErrorActionPreference = "Stop"
$src = Join-Path $EpDir "english.srt"
if (-not (Test-Path -LiteralPath $src)) { throw "Не знайдено $src" }

$raw = (Get-Content -LiteralPath $src -Raw -Encoding UTF8) -replace "`r`n", "`n"
$blocks = $raw.Trim() -split "\n\s*\n" | Where-Object { $_.Trim() -match '^\d+\r?\n' }
$chunkSize = [math]::Ceiling($blocks.Count / 3)

for ($i = 0; $i -lt 3; $i++) {
    $start = $i * $chunkSize
    if ($start -ge $blocks.Count) { break }
    $end = [math]::Min($start + $chunkSize - 1, $blocks.Count - 1)
    $out = Join-Path $EpDir ("part_{0}.txt" -f ($i + 1))
    [System.IO.File]::WriteAllText($out, ($blocks[$start..$end] -join "`r`n`r`n"), [System.Text.UTF8Encoding]::new($false))
}
Write-Host "Розбито $($blocks.Count) блоків у $EpDir"
```

`merge_srt.ps1`:

```powershell
[CmdletBinding()]
param([Parameter(Mandatory)][string]$EpDir)

$ErrorActionPreference = "Stop"
$parts = 1..3 | ForEach-Object {
    $p = Join-Path $EpDir ("part_{0}_uk.txt" -f $_)
    if (-not (Test-Path -LiteralPath $p)) { throw "Не знайдено $p" }
    $txt = (Get-Content -LiteralPath $p -Raw -Encoding UTF8).Trim()
    $txt = $txt -replace '^```(?:srt|txt)?\s*', '' -replace '\s*```$', ''
    $txt.Trim()
}

$out = Join-Path $EpDir "ukrainian.srt"
[System.IO.File]::WriteAllText($out, (($parts -join "`r`n`r`n") + "`r`n"), [System.Text.UTF8Encoding]::new($false))
Write-Host "Зібрано $out"```

`dub_uk.ps1`:

```powershell
[CmdletBinding()]
param(
    [Parameter(Mandatory)][string]$EpDir,
    [string]$Voice         = "uk-UA-OstapNeural",
    [double]$OrigVol       = 0.15,
    [double]$DubVol        = 1.05,
    [double]$MaxTempo      = 1.75,
    [int]$MinValidBytes    = 5120,
    [int]$MaxRetries       = 3,
    [switch]$RebuildCache
)

$ErrorActionPreference = "Stop"
if (Get-Variable -Name PSNativeCommandUseErrorActionPreference -ErrorAction SilentlyContinue) {
    $PSNativeCommandUseErrorActionPreference = $false
}

foreach ($tool in @("ffmpeg", "ffprobe", "edge-tts")) {
    if (-not (Get-Command $tool -ErrorAction SilentlyContinue)) {
        throw "Не знайдено утиліту в PATH: $tool"
    }
}

$epName    = Split-Path -Leaf $EpDir
$VideoPath = Join-Path $EpDir "$epName.mp4"
$SrtPath   = Join-Path $EpDir "ukrainian.srt"
$EngSrt    = Join-Path $EpDir "english.srt"
$OutPath   = Join-Path $EpDir "${epName}_uk.mp4"

if (-not (Test-Path -LiteralPath $VideoPath)) { throw "Не знайдено відео: $VideoPath" }
if (-not (Test-Path -LiteralPath $SrtPath))   { throw "Не знайдено SRT: $SrtPath" }

$cacheDir = Join-Path $EpDir "tts_uk_cache"
$partsDir = Join-Path $EpDir "tts_uk_parts"
if ($RebuildCache -and (Test-Path -LiteralPath $partsDir)) {
    Remove-Item -LiteralPath $partsDir -Recurse -Force
}
New-Item -ItemType Directory -Force -Path $cacheDir, $partsDir | Out-Null

function Parse-SrtTimeMs([string]$t) {
    if ($t -match '^(\d{2}):(\d{2}):(\d{2})[,.](\d{3})$') {
        return (([int]$Matches[1] * 3600) + ([int]$Matches[2] * 60) + [int]$Matches[3]) * 1000 + [int]$Matches[4]
    }
    throw "Некоректний таймкод: $t"
}

function Get-MediaDurationMs([string]$file) {
    $out = & ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 $file
    if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($out)) {
        throw "ffprobe не зміг прочитати тривалість: $file"
    }
    return [double]::Parse($out.Trim(), [System.Globalization.CultureInfo]::InvariantCulture) * 1000.0
}

function Build-AtempoChain([double]$tempo) {
    $chain = New-Object System.Collections.Generic.List[string]
    $rem = $tempo
    while ($rem -gt 2.0) { $chain.Add("atempo=2.0"); $rem /= 2.0 }
    while ($rem -lt 0.5) { $chain.Add("atempo=0.5"); $rem /= 0.5 }
    $chain.Add(("atempo={0:F3}" -f $rem).Replace(',', '.'))
    return ($chain -join ",")
}

function Test-ValidMp3([string]$Path, [int]$MinBytes) {
    if (-not (Test-Path -LiteralPath $Path)) { return $false }
    $len = (Get-Item -LiteralPath $Path).Length
    return ($len -ge $MinBytes)
}

function Invoke-EdgeTtsWithRetry {
    param(
        [string]$VoiceName,
        [string]$Text,
        [string]$OutMp3,
        [int]$Index,
        [int]$Total,
        [int]$MinBytes,
        [int]$Retries
    )

    for ($attempt = 1; $attempt -le $Retries; $attempt++) {
        if (Test-Path -LiteralPath $OutMp3) {
            Remove-Item -LiteralPath $OutMp3 -Force -ErrorAction SilentlyContinue
        }

        try {
            & edge-tts --voice $VoiceName --text $Text --write-media $OutMp3 2>$null | Out-Null
            $exitCode = $LASTEXITCODE
        }
        catch {
            $exitCode = -1
            Write-Host ("[RETRY {0}/{1}] seg_{2:D4} ({3}/{4}): виняток edge-tts — {5}" -f $attempt, $Retries, $Index, $Index, $Total, $_.Exception.Message) -ForegroundColor Yellow
        }

        if ($exitCode -eq 0 -and (Test-ValidMp3 -Path $OutMp3 -MinBytes $MinBytes)) {
            if ($attempt -gt 1) {
                $sizeKb = [math]::Round(((Get-Item -LiteralPath $OutMp3).Length / 1KB), 1)
                Write-Host ("[OK-RETRY] seg_{0:D4}: відновлено на спробі {1}/{2} ({3} КБ)" -f $Index, $attempt, $Retries, $sizeKb) -ForegroundColor Green
            }
            return $true
        }

        $actualBytes = if (Test-Path -LiteralPath $OutMp3) { (Get-Item -LiteralPath $OutMp3).Length } else { 0 }
        Write-Host ("[WARN] seg_{0:D4} ({1}/{2}): спроба {3}/{4} дала {5} Б (код {6}, поріг {7} Б). Пауза перед повтором..." -f $Index, $Index, $Total, $attempt, $Retries, $actualBytes, $exitCode, $MinBytes) -ForegroundColor Yellow

        if ($attempt -lt $Retries) {
            Start-Sleep -Seconds ($attempt * 2)
        }
    }

    if (Test-Path -LiteralPath $OutMp3) {
        Remove-Item -LiteralPath $OutMp3 -Force -ErrorAction SilentlyContinue
    }
    return $false
}

function Invoke-FfmpegChecked([string[]]$Arguments) {
    $fullArgs = @("-loglevel", "error", "-y") + $Arguments
    & ffmpeg @fullArgs
    if ($LASTEXITCODE -ne 0) {
        throw "ffmpeg завершився з кодом $LASTEXITCODE для аргументів: $($Arguments -join ' ')"
    }
}

function Format-ConcatPath([string]$Path) {
    $norm = ([System.IO.Path]::GetFullPath($Path)) -replace '\\', '/'
    return "file '" + ($norm -replace "'", "'\''") + "'"
}

$videoMs = Get-MediaDurationMs $VideoPath

$raw = (Get-Content -LiteralPath $SrtPath -Raw -Encoding UTF8) -replace "`r`n", "`n"
$blocks = $raw.Trim() -split "\n\s*\n"

$entries = @()
$idx = 0
foreach ($b in $blocks) {
    $lines = $b -split "\n"
    if ($lines.Count -lt 3) { continue }
    if ($lines[1].Trim() -notmatch '(\d{2}:\d{2}:\d{2}[,.]\d{3})\s*-->\s*(\d{2}:\d{2}:\d{2}[,.]\d{3})') { continue }

    $startMs = [double](Parse-SrtTimeMs $Matches[1])
    $endMs   = [double](Parse-SrtTimeMs $Matches[2])
    $text    = (($lines[2..($lines.Count - 1)] -join " ") -replace '<[^>]+>', '' -replace '\s+', ' ').Trim()

    # Відсікаємо порожні блоки та «голу» пунктуацію без літер/цифр
    $cleanText = ($text -replace "[^\p{L}\p{N}\s]", "").Trim()
    if ([string]::IsNullOrWhiteSpace($cleanText)) { continue }

    $idx++
    $entries += [PSCustomObject]@{
        Index   = $idx
        StartMs = [math]::Min($videoMs, [math]::Max(0.0, $startMs))
        EndMs   = [math]::Min($videoMs, [math]::Max($startMs + 350.0, $endMs))
        Text    = $text
    }
}

$total = $entries.Count
Write-Host "Реплік: $total | Тривалість відео: $([math]::Round($videoMs/1000, 1)) с | Поріг кешу: $MinValidBytes Б"

$cursorMs     = 0.0
$concatList   = Join-Path $partsDir "concat.txt"
$concatLines  = New-Object System.Collections.Generic.List[string]
$clippedCount = 0
$rebuiltSmall = 0
$failedSegs   = New-Object System.Collections.Generic.List[int]
$done         = 0

for ($i = 0; $i -lt $total; $i++) {
    $e = $entries[$i]
    $done++
    $rawMp3 = Join-Path $cacheDir ("seg_{0:D4}.mp3" -f $e.Index)

    $needGen = $true
    if (-not $RebuildCache -and (Test-Path -LiteralPath $rawMp3)) {
        $len = (Get-Item -LiteralPath $rawMp3).Length
        if ($len -ge $MinValidBytes) {
            $needGen = $false
        } else {
            $rebuiltSmall++
            Write-Host ("[CACHE-DROP] seg_{0:D4}: знайдено малий файл ({1} Б < {2} Б), перегенерую..." -f $e.Index, $len, $MinValidBytes) -ForegroundColor Cyan
        }
    }

    if ($needGen) {
        $ok = Invoke-EdgeTtsWithRetry `
            -VoiceName $Voice `
            -Text $e.Text `
            -OutMp3 $rawMp3 `
            -Index $e.Index `
            -Total $total `
            -MinBytes $MinValidBytes `
            -Retries $MaxRetries

        if (-not $ok) {
            $failedSegs.Add($e.Index)
            Write-Host ("[FAIL] seg_{0:D4}: не вдалося отримати валідний MP3 після {1} спроб; підставляю тишу під таймкод." -f $e.Index, $MaxRetries) -ForegroundColor Red
        }
    }

    if ($done % 50 -eq 0 -or $done -eq $total) { Write-Host "Оброблено $done / $total..." }

    # Жорстка прив'язка до таймкоду: якщо попередня фраза вилізла за межі — не накопичуємо зсув далі
    $startMs = [math]::Max($cursorMs, $e.StartMs)
    $gapMs   = $startMs - $cursorMs
    if ($gapMs -gt 5) {
        $silWav = Join-Path $partsDir ("sil_{0:D4}.wav" -f $e.Index)
        $sec = ($gapMs / 1000.0).ToString("0.000", [System.Globalization.CultureInfo]::InvariantCulture)
        Invoke-FfmpegChecked @("-f", "lavfi", "-i", "anullsrc=r=48000:cl=stereo", "-t", $sec, "-c:a", "pcm_s16le", $silWav)
        $concatLines.Add((Format-ConcatPath $silWav))
        $cursorMs += $gapMs
    }

    # Вікно до старту наступної репліки (з невеликим буфером 80 мс)
    $nextStartMs = if ($i -lt ($total - 1)) { [math]::Max($e.EndMs, $entries[$i + 1].StartMs - 80.0) } else { $videoMs }
    $slotMs = [math]::Max(350.0, $nextStartMs - $startMs)
    $segWav = Join-Path $partsDir ("seg_{0:D4}.wav" -f $e.Index)

    if (-not (Test-ValidMp3 -Path $rawMp3 -MinBytes $MinValidBytes)) {
        $sec = ($slotMs / 1000.0).ToString("0.000", [System.Globalization.CultureInfo]::InvariantCulture)
        Invoke-FfmpegChecked @("-f", "lavfi", "-i", "anullsrc=r=48000:cl=stereo", "-t", $sec, "-c:a", "pcm_s16le", $segWav)
        $finalMs = $slotMs
    } else {
        $durMs = Get-MediaDurationMs $rawMp3
        if ($durMs -gt $slotMs) {
            $tempo = [math]::Min($MaxTempo, ($durMs / $slotMs))
            $filter = Build-AtempoChain $tempo
            Invoke-FfmpegChecked @("-i", $rawMp3, "-af", "$filter,aresample=48000,aformat=sample_fmts=s16:channel_layouts=stereo", "-c:a", "pcm_s16le", $segWav)
            $finalMs = Get-MediaDurationMs $segWav
            if ($finalMs -gt $slotMs) {
                $clippedCount++
                $trimSec = ($slotMs / 1000.0).ToString("0.000", [System.Globalization.CultureInfo]::InvariantCulture)
                $trimmedWav = Join-Path $partsDir ("seg_{0:D4}_trim.wav" -f $e.Index)
                Invoke-FfmpegChecked @("-i", $segWav, "-t", $trimSec, "-af", "afade=t=out:st=$([math]::Max(0, ($slotMs/1000.0)-0.04).ToString('0.000',[System.Globalization.CultureInfo]::InvariantCulture)):d=0.04", "-c:a", "pcm_s16le", $trimmedWav)
                $segWav = $trimmedWav
                $finalMs = $slotMs
            }
        } else {
            Invoke-FfmpegChecked @("-i", $rawMp3, "-af", "aresample=48000,aformat=sample_fmts=s16:channel_layouts=stereo", "-c:a", "pcm_s16le", $segWav)
            $finalMs = Get-MediaDurationMs $segWav
        }
    }

    $concatLines.Add((Format-ConcatPath $segWav))
    $cursorMs += $finalMs
}

# Добиваємо тишею до точної тривалості відео, щоб фінальна доріжка не обривалася раніше
if ($videoMs - $cursorMs -gt 20) {
    $tailWav = Join-Path $partsDir "tail_silence.wav"
    $tailSec = (($videoMs - $cursorMs) / 1000.0).ToString("0.000", [System.Globalization.CultureInfo]::InvariantCulture)
    Invoke-FfmpegChecked @("-f", "lavfi", "-i", "anullsrc=r=48000:cl=stereo", "-t", $tailSec, "-c:a", "pcm_s16le", $tailWav)
    $concatLines.Add((Format-ConcatPath $tailWav))
}

[System.IO.File]::WriteAllLines($concatList, $concatLines, [System.Text.UTF8Encoding]::new($false))

$dubWav = Join-Path $EpDir "dub_uk.wav"
Write-Host "Склеюю $dubWav ..."
Invoke-FfmpegChecked @("-f", "concat", "-safe", "0", "-i", $concatList, "-c:a", "pcm_s16le", $dubWav)

$filterComplex = "[0:a]volume=$OrigVol[orig];[1:a]volume=$DubVol[dub];[orig][dub]amix=inputs=2:duration=first:dropout_transition=2[aout]"
$hasEng = Test-Path -LiteralPath $EngSrt

Write-Host "Зводжу з відео та субтитрами у $OutPath ..."
if ($hasEng) {
    $ffArgs = @(
        "-i", $VideoPath, "-i", $dubWav, "-i", $SrtPath, "-i", $EngSrt,
        "-filter_complex", $filterComplex,
        "-map", "0:v", "-map", "[aout]", "-map", "2:s", "-map", "3:s",
        "-c:v", "copy", "-c:a", "aac", "-b:a", "192k", "-c:s", "mov_text",
        "-metadata:s:s:0", "language=ukr", "-metadata:s:s:0", "title=Ukrainian",
        "-metadata:s:s:1", "language=eng", "-metadata:s:s:1", "title=English",
        "-disposition:s:0", "default", "-disposition:s:1", "0",
        $OutPath
    )
} else {
    $ffArgs = @(
        "-i", $VideoPath, "-i", $dubWav, "-i", $SrtPath,
        "-filter_complex", $filterComplex,
        "-map", "0:v", "-map", "[aout]", "-map", "2:s",
        "-c:v", "copy", "-c:a", "aac", "-b:a", "192k", "-c:s", "mov_text",
        "-metadata:s:s:0", "language=ukr", "-metadata:s:s:0", "title=Ukrainian",
        "-disposition:s:0", "default",
        $OutPath
    )
}
Invoke-FfmpegChecked $ffArgs
Write-Host "Готово! Підрізаних по вікну фрагментів: $clippedCount | Перегенеровано малих кеш-файлів: $rebuiltSmall"
if ($failedSegs.Count -gt 0) {
    Write-Host ("Провалені сегменти (підставлено тишу): {0}" -f ($failedSegs -join ", ")) -ForegroundColor Red
}
```

### Що траплялось в процесі

- **Биті 0-КБ або 4-КБ сегменти:** при обривах мережі `edge-tts` іноді лишає підозріло малий файл. Перевірка `-MinValidBytes 5120` видаляє такий файл і його і робить повторну спробу його завантаження.
- **Подвійне розширення `part_3_uk_txt.txt`:** яке іноді мають завантажені файли перекладу. Уважно переглядаємо імена і видаляємо зайвий _txt.
- **MaxTempo 1.75** спочатку було рівним 1.55, але місцями мова відставала від відео. Після опису проблеми Gemini допомогла провести уточнюючий експеримент і підказала вірне значення.