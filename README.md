<!-- ÖDEV BÖLÜMÜ: başlangıç -->
<div align="center">

# 🔍 Terminal aramasında Türkçe ve Kiril harf düzeltmesi

**Açık Kaynak Ödevi · herdr** · Çözülen issue: [herdrdev/herdr#6368](https://github.com/herdrdev/herdr/issues/6368)

**Hüseyin Baturalp Yiğit** · 23291030

[![Arama testleri](https://github.com/yigitbaturalp2-svg/herdr-app/actions/workflows/odev-search-tests.yml/badge.svg)](https://github.com/yigitbaturalp2-svg/herdr-app/actions/workflows/odev-search-tests.yml)
![Dil](https://img.shields.io/badge/d%C3%BCzeltme-Zig-f7a41d)
![Testler](https://img.shields.io/badge/yeni_test-5-2ea043)
![Patch](https://img.shields.io/badge/patch-.patch%20dosyas%C4%B1-blue)

<img src="docs/odev/once-sonra.gif" width="640" alt="Aynı ekran: önce 1 eşleşme, sonra 3 eşleşme">

</div>

---

## 1. Sorun ne?

herdr'nin terminal içi aramasında (macOS'ta <kbd>Cmd</kbd>+<kbd>F</kbd>, Linux ve Windows'ta <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd>) büyük/küçük harf ayrımı yapılmıyor. Ama bu yalnızca İngilizce harflerde geçerli:

| Aranan | Ekranda olanlar | Eski sürüm | Düzeltilmiş sürüm |
|---|---|:---:|:---:|
| `hello` | Hello · HELLO · hello | ✅ 3/3 | ✅ 3/3 |
| `привет` | Привет · ПРИВЕТ · привет | ❌ 1/3 | ✅ 3/3 |
| `ağaç` | Ağaç · AĞAÇ · ağaç | ❌ 2/3 | ✅ 3/3 |

Rusça çalışan bir kullanıcı bu hatayı [#6368](https://github.com/herdrdev/herdr/issues/6368) ile bildirdi. Türkçede de aynı sorun var: **Ç, Ğ, Ş, Ö, Ü** büyük yazıldığında arama onları bulmuyor. `Ağaç` bulunuyor çünkü ilk harf `A` İngilizce bir harf, `AĞAÇ` ise bulunmuyor.

<p align="center"><img src="docs/odev/once-sonra.png" width="900" alt="Önce/sonra karşılaştırma: gerçek herdr-app ekran görüntüleri"></p>

> Görüntüler bu repodan derlenen gerçek `herdr-app` penceresinden alındı (`herdr-app shot`). Aynı terminal, aynı metin, aynı arama; değişen tek şey düzeltme.

## 2. Kök neden: hata nerede?

Arama herdr'nin Rust kodunda değil. herdr, terminal motoru olarak **Zig** ile yazılmış [Ghostty](https://github.com/ghostty-org/ghostty)'nin `libghostty-vt` kütüphanesini kullanıyor (`vendor/ghostty`) ve aramayı ona yaptırıyor:

```mermaid
flowchart LR
    A["Kullanıcı<br/>Cmd+F: привет"] --> B["herdr-app<br/>src/terminal.rs"]
    B --> C["src/vt.rs<br/>ghostty_search_set()"]
    C --> D["libghostty-vt (Zig)<br/>SlidingWindow.next()"]
    D --> E["std.ascii.indexOfIgnoreCase<br/>❌ yalnızca A–Z"]
    style E fill:#5c1f1f,stroke:#f85149,color:#fff
```

Hatalı satır ([sliding_window.zig#L196](https://github.com/ghostty-org/ghostty/blob/291fd050b9e9c293c8adb6a140742649b7e42d3a/src/terminal/search/sliding_window.zig#L196)):

```zig
if (std.ascii.indexOfIgnoreCase(slices[0], self.needle)) |idx| {
```

`std.ascii.indexOfIgnoreCase` baytları tek tek karşılaştırır ve yalnızca `A–Z` / `a–z` aralığındaki baytları eşit sayar. Türkçe ve Kiril harfler UTF-8'de **birden fazla bayttan** oluşur ve büyük/küçük hâlleri bu aralığın dışında kalır:

| Harf | UTF-8 baytları | Harf | UTF-8 baytları | ASCII karşılaştırması |
|:---:|---|:---:|---|:---:|
| `A` | `41` | `a` | `61` | ✅ eşit sayılır |
| `Ğ` | `C4 9E` | `ğ` | `C4 9F` | ❌ farklı |
| `П` | `D0 9F` | `п` | `D0 BF` | ❌ farklı |

Bu kod Ghostty'nin ana dalında da hâlâ aynı (`std.ascii.findIgnoreCase`), yani sorun üst projede de çözülmemiş.

## 3. Çözüm

Değişiklik tek bir dosyada: [`src/terminal/search/sliding_window.zig`](https://github.com/yigitbaturalp2-svg/ghostty/commit/4e6f82299141a6d4f0b8640480014115396970d3) (Ghostty fork'u, `odev/unicode-search` dalı).

```mermaid
flowchart TD
    N["Aranan metin"] --> Q{"Hepsi ASCII mi?"}
    Q -- Evet --> F["Eski hızlı yol<br/>std.ascii.indexOfIgnoreCase"]
    Q -- Hayır --> U["Harf harf karşılaştır"]
    U --> D["UTF-8 çöz<br/>(geri aramada ters baytlar)"]
    D --> L{"Bayt uzunlukları eşit mi?"}
    L -- Hayır --> X["Eşleşme yok"]
    L -- Evet --> C["Unicode case folding<br/>uucode case_folding_full"]
    C --> M["Eşit ise eşleşme ✅"]
    style F fill:#1f3d2a,stroke:#3fb950,color:#fff
    style M fill:#1f3d2a,stroke:#3fb950,color:#fff
```

Öne çıkan kararlar:

1. **İngilizce aramalar hiç değişmedi.** Aranan metin tamamen ASCII ise eski, hızlı fonksiyon aynen çalışıyor. Bu yüzden bu düzeltmenin `hello` gibi aramalarda performansa ve davranışa etkisi yok.
2. **Unicode case folding.** Ghostty'nin zaten kullandığı `uucode` kütüphanesindeki `case_folding_full` tablosu kullanıldı. Yeni bir bağımlılık eklenmedi.
3. **Eşleşme uzunluğu korunuyor.** İki harf yalnızca UTF-8 uzunlukları aynıysa eşleşiyor. Böylece her eşleşme tam olarak aranan metin kadar bayt tutuyor ve vurgulama, sayfa geçişi ve bellek temizleme mantığına dokunmak gerekmedi.
4. **Geriye doğru arama.** Ghostty geriye aramada baytları ters çeviriyor (`std.mem.reverse`). Yazılan UTF-8 çözücü ters çevrilmiş baytları da doğru okuyor.

Kodun özü:

```zig
fn indexOfIgnoreCase(self: *const SlidingWindow, haystack: []const u8) ?usize {
    const needle = self.needle;
    if (isAscii(needle)) return std.ascii.indexOfIgnoreCase(haystack, needle);
    ...
    while (i + needle.len <= haystack.len) : (i += 1) {
        if (matchesIgnoreCase(haystack[i..], needle, reversed)) return i;
    }
    return null;
}

fn foldCodepoint(cp: u21) u21 {
    if (cp < 0x80) return std.ascii.toLower(@intCast(cp));
    var buffer: [1]u21 = undefined;
    const folded = uucode.get(.case_folding_full, cp).with(&buffer, cp);
    return if (folded.len == 1) folded[0] else cp;
}
```

## 4. Kanıt: testler

5 yeni test eklendi:

| Test | Ne kontrol ediyor |
|---|---|
| `case insensitive Cyrillic` | `привет` → Привет, ПРИВЕТ, привет (ileri arama) |
| `case insensitive Cyrillic reversed` | aynısı, geriye arama (ters bayt düzeni) |
| `case insensitive Turkish` | `ağaç` → AĞAÇ, ağaç, Ağaç |
| `case insensitive Turkish reversed` | aynısı, geriye arama |
| `non-ASCII needle does not match other letters` | `ğ` araması `g` / `G` bulmuyor (yanlış eşleşme yok) |

<p align="center"><img src="docs/odev/testler.png" width="820" alt="Gerçek test çıktısı: düzeltme olmadan 4 test kırılıyor, düzeltmeyle hepsi geçiyor"></p>

- **Düzeltme olmadan** yeni testler kırılıyor (`expected 0, found 13`), yani hatayı gerçekten yakalıyorlar.
- **Düzeltmeyle** `SlidingWindow` testlerinin hepsi geçiyor. `libghostty-vt`'nin tüm test paketi de geçiyor: **6724/6778 test başarılı, 54 atlandı, 0 başarısız** (macOS, Zig 0.16.0).
- Testler her push'ta GitHub Actions'ta (Ubuntu) yeniden çalışıyor; üstteki rozet son sonucu gösteriyor. macOS'ta tüm paket yerelde çalıştırıldı (yukarıdaki 6724/6778 sonucu).

## 5. Kendin dene

```sh
git clone --recurse-submodules https://github.com/yigitbaturalp2-svg/herdr-app.git
cd herdr-app/vendor/ghostty
zig build test-lib-vt -Dtest-filter=SlidingWindow --summary all   # Zig 0.16.0
```

Uygulamada görmek için `just build` ile derleyip bir terminalde şunu çalıştır, sonra <kbd>Cmd</kbd>+<kbd>F</kbd> ile `привет` veya `ağaç` ara:

```sh
printf 'Hello HELLO hello\nПривет ПРИВЕТ привет\nAğaç AĞAÇ ağaç\n'
```

## 6. Patch

| Dosya | İçerik |
|---|---|
| [`docs/odev/0001-terminal-case-insensitive-search-for-non-ASCII-text.patch`](docs/odev/0001-terminal-case-insensitive-search-for-non-ASCII-text.patch) | Ghostty düzeltmesi (`git format-patch`) |

Başka bir herdr kopyasına uygulamak için:

```sh
git -C vendor/ghostty am ../../docs/odev/0001-terminal-case-insensitive-search-for-non-ASCII-text.patch
```

Bu fork'ta `vendor/ghostty` alt modülü düzeltmeyi içeren [yigitbaturalp2-svg/ghostty@`odev/unicode-search`](https://github.com/yigitbaturalp2-svg/ghostty/tree/odev/unicode-search) dalına bağlandı.

## 7. Sınırlar ve sonraki adım

- **Büyük `İ` ↔ küçük `i`:** `İ` UTF-8'de 2 bayt, `i` 1 bayt. Eşleşme uzunluğu korunması gerektiği için bu ikisi henüz eşleşmiyor; `ı` ↔ `I` de dile özgü bir kural olduğundan Unicode'un varsayılan eşlemesinde yok. Çözmek için aramanın, eşleşme uzunluğu aranan metinden farklı olan sonuçları da desteklemesi gerekiyor.

<!-- ÖDEV BÖLÜMÜ: bitiş -->

---

# Herdr

Herdr is a desktop app for terminals and coding agents. Keep work in spaces, see which agents need you, and leave terminals running when you close the window.

## Install

### Linux and macOS

```sh
curl -fsSL https://releases.herdr.dev/app/install.sh | sh
```

Linux needs a desktop session and a working Vulkan driver. macOS builds are available for Apple Silicon; Intel Mac users can [build from source](#build-from-source). Linux builds are x86-64 and ARM64.

The installer adds Herdr to your apps and puts the command in `~/.local/bin`.
Add that folder to your PATH if the installer asks.
On macOS the app lives in `~/Applications/Herdr.app`.
For drag-and-drop installation on Apple Silicon, download [Herdr.dmg](https://releases.herdr.dev/app/Herdr.dmg) and drag Herdr to Applications.

On macOS (Apple Silicon), you can also install with [Homebrew](https://brew.sh/):

```sh
brew install --cask herdr-app
```

### Windows

Run in PowerShell on x64 Windows with curl and tar installed (Windows 10 1803 or newer):

```powershell
irm https://releases.herdr.dev/app/install.ps1 | iex
```

Herdr appears in the Start menu. The installer adds `%LOCALAPPDATA%\Programs\herdr-app` to your user PATH. Open a new terminal to pick it up.

The shell and PowerShell installers download and run code. Read the [shell installer](distribution/install.sh) or [PowerShell installer](distribution/install.ps1) first if you prefer.
They also install [herdr-core](https://github.com/herdrdev/herdr-core) if it is missing.
The app can help install or update a core it cannot use.

## Find your work

A **space** holds work on one machine, usually in one repo. Each space has **tabs**. Split a tab into **panes** to put terminals or mod panels beside each other.

An unnamed space follows its first terminal's folder. Name a space or tab when you want a label that stays.
New tabs start in the focused terminal's folder.

The agents sidebar brings agents from your spaces into one list, including workers started by another agent.
Agents that report status show as:

- **Working:** still busy.
- **Blocked:** waiting for you.
- **Done:** finished while you were looking elsewhere.
- **Idle:** not working, or a finished agent you have looked at.

Click an agent to see it. A worker without a pane opens in **peek**, over your tab. Keep it as a tab if you want it beside your other work.
Ctrl-click a live terminal address in terminal text to peek at it; use Cmd-click on macOS.
An address such as `t7` means a terminal on the same machine as the terminal showing it. `vps/t7` names one on another machine.

The window arranges terminals. The core runs them.
Closing the window leaves them running; closing a pane or tab ends its terminals.
After a reboot or core crash, kept panes come back in their last folders.
A program that tells the terminal how to resume it ([OSC 7577](https://www.superlogical.com/rex/docs/build/program-resume), pi does) starts again there; other panes get a fresh shell.

## Work on another machine

Add an SSH machine from Settings → Machines or the sidebar's Add machine action.
Pick a host from your SSH config or type how SSH reaches it.
Spaces on that machine run their terminals there, not on your computer.

Each machine keeps its spaces, tabs and splits in its core. Connected screens share that structure and the live terminals, but keep their own focus and zoom.
Remote work keeps running when your local window closes or your laptop sleeps, as long as the remote machine and core stay up.

## Make it yours

Open the command palette to find an action by name, or open Settings to change fonts, colors, sounds and other preferences.
Settings > Look also adjusts terminal line height, cell width and scroll speed. All default to 100%; layouts can override them with `terminal_line_height` (0.8–2), `terminal_cell_width` (0.8–2) and `terminal_scroll_speed` (0.1–5).
The built-in layouts include Herdr, Terminals and Herdr 98.
A **layout** arranges the window. **Mods** are small JavaScript programs that draw its panels, menus and dialogs.

Duplicate a shipped layout or mod before changing its structure or code. Your copies stay yours; Herdr updates the shipped ones on start.
Save a personal layout, mod or key file and the window reloads it.
A broken edit keeps the last good version and reports the error.

Ctrl+Shift+P shows every command and its key (Cmd+Shift+P on macOS). Change any key in `keys.json`; see [the keys section](defaults/AGENTS.md#keys-keysjson) of the mod guide for the format, including JSON objects for named, typed command arguments.

On macOS, Cmd+A selects the terminal's whole screen and scrollback, ready for Cmd+C.
In vim and other alternate-screen apps, it selects only that screen.
Linux and Windows keep Ctrl+A for the shell; bind `terminal.select_all` in `keys.json` if desired.

[Layouts and mods](docs/mods.md) · [Commands](docs/commands.md)

## Updates and privacy

Installed releases check for updates in the background and download a new app beside the running one. It takes over when you quit and reopen, or choose the update action. Your terminals keep running in the core.
Settings → Updates shows what is available. What's New opens after an update; you can open it again from the command palette.
Builds from source do not update themselves.

Usage telemetry is on by default in releases. Turn it off in Settings → Privacy.
Mods are trusted code, not sandboxed extensions. Read [security and privacy](docs/security.md) before installing someone else's mod.

## For agents

```sh
herdr-app --skill
```

This prints the agent guide for driving the window. The herdr-core skill points agents here.
Use herdr-core for running and coordinating programs; use the app to change what you see.

```sh
herdr-app ls
herdr-app status
herdr-app commands
```

The first two inspect the open window. The command list also works without one.
See the [command reference](docs/commands.md) for arguments.

## Build from source

For bugs, mod API requests and code contributions, see [Contributing](CONTRIBUTING.md).

Clone this repo with its submodules. Use Rust 1.95.0 and Zig 0.16.0, the versions used in [CI](.github/workflows/ci.yml).
Linux needs the development packages listed in that workflow.

```sh
git clone --recurse-submodules https://github.com/herdrdev/herdr-app.git
cd herdr-app
just build
just test
just install
```

Install [just](https://github.com/casey/just) to use these recipes.
The platform installer builds a release and adds the app to your desktop.
On Linux it links to this checkout, so keep the checkout in place.
Quit and reopen Herdr to use the new build.

Documentation checks also need [Bun](https://bun.sh): `just docs-check` checks generated pages and CLI examples; `just docs-generate` refreshes the reference pages.

To compare drawing changes on Windows, Linux or macOS, run the same fixed workloads against each build:

```sh
python scripts/bench.py --bin <app executable> --set spinners --seconds 20
```

The runner requires `hc` on PATH and uses the Python executable running the script. It prints a unique artifact folder with the run settings, counters and results, then stops its private app, terminals and core. Every set uses Python fixture programs; the default set’s TUI workload replaces historical `btop` measurements. `--only spinners` measures just the quiet native spinner scenario. `--set titles` runs eight agents whose titles spin after a prefix (`π ⠹ task`) on the main layout. Keep the window visible and the display awake, and compare the same window activity and display settings; inactive windows may draw at a lower rate. Windows records visibility, foreground activity and display Hz at each measurement boundary; other platforms mark these observations unavailable. Visibility does not establish occlusion. Draws are window render calls. Render-to-paint elapsed time stops before scene finalization, backend drawing, uploads and presentation; it is separate from OS process CPU time. Neither measures physical presentation or the FPS HUD’s derived MAX FPS.

`python scripts/bench_compare.py ghostty --root <artifact folder>` reuses a run’s fake agent for the macOS comparison. Benchmark checks: `python -m unittest discover -s scripts -p test_bench.py`.
