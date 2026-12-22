# DoomForge — launcher Android de source ports id Tech 1 (Fase 1)

Launcher em Kotlin + Jetpack Compose que escolhe engine, IWAD, mods (com ordem de carga) e
argumentos, e inicia a engine como biblioteca nativa (`libengine_<id>.so`) dentro de uma
`SDLActivity`. **Fase 1: 1 engine integrada de ponta a ponta (PrBoom+).** As outras 11 já aparecem
na UI, mas só são compiladas na Fase 3.

## Estado honesto da Fase 1

| Parte | Situação |
|---|---|
| Lógica do launcher (`data/`: WAD, scanner, argumentos, registro das 12 engines) | **Compilada e testada** (41 verificações, `tools/selftest/run.sh`) |
| `CMakeLists.txt` + integração PrBoom+ + ponte JNI | **Configurados e compilados com clang no host** (SDL2 + PrBoom+ + JNI, zero erros); lista de fontes comparada com a oficial (105/105) |
| `prboom-plus.wad` (dados internos do PrBoom+) | **Gerado de verdade** por `scripts/build_prboom_wad.sh` |
| UI Compose, ViewModel, Importer, ProfileStore, GameActivity | Escritos com cuidado, **ainda não compilados** (precisam do Android SDK/Maven) |
| Build Android com NDK (cross-compile ARM64) | **Não executado** |
| Execução no aparelho | **Não testada** |

Ou seja: o primeiro `./gradlew assembleDebug` pode revelar erros de compilação na UI ou
particularidades do NDK. Mande a saída do erro que eu corrijo.

## Estrutura

```
DoomForge/
├── app/
│   ├── build.gradle.kts             SDK/NDK, abiFilters, args do CMake, deps (Compose, reorderable)
│   └── src/main/
│       ├── AndroidManifest.xml      MainActivity (launcher) + GameActivity (processo :game)
│       ├── cpp/
│       │   ├── CMakeLists.txt       SDL2 (uma vez) + libdoomforge.so + loop de engines
│       │   ├── jni/jni_bridge.cpp   prepare(): HOME/DOOMWADDIR/chdir; nativeVersion()
│       │   └── engines/prboomplus.cmake   libengine_prboomplus.so (software, sem GL)
│       ├── java/com/doomforge/launcher/
│       │   ├── MainActivity.kt
│       │   ├── data/   (puro, testável)  GameFiles, WadReader, LibraryScanner,
│       │   │           EngineRegistry (12 engines), ArgsBuilder
│       │   │   data/   (Android)         AppPaths, Importer (SAF), ProfileStore, DeviceCaps
│       │   ├── game/   GameActivity (herda SDLActivity), NativeBridge (JNI), GameLauncher
│       │   └── ui/     LauncherViewModel, LauncherScreen (4 abas), Theme
│       └── res/
├── scripts/   fetch_third_party.sh · build_prboom_wad.sh · prboom_wad/CMakeLists.txt
├── tools/selftest/   testes da lógica pura
├── .github/workflows/android.yml
└── third_party/   (preenchida pelo script: SDL2 release-2.30.9, PrBoom+)
```

Como uma engine vira `.so`: cada `engines/<id>.cmake` chama `doomforge_add_engine(<id> ...)`,
que gera `libengine_<id>.so` ligada à `libSDL2.so` compartilhada. O `GameActivity` carrega
`["SDL2", "engine_<id>"]` e o SDL chama o `SDL_main` da última biblioteca. O `main()` da engine
vira `SDL_main` automaticamente no Android via `SDL.h`.

## Compilar o APK localmente

Requisitos: Android Studio (ou SDK + JDK 17), NDK `27.2.12479018`, CMake `3.22.1`, git, cmake e um compilador C no computador.

```bash
./scripts/fetch_third_party.sh      # baixa SDL2 e PrBoom+ em third_party/
./scripts/build_prboom_wad.sh       # gera assets/engines/prboomplus/prboom-plus.wad
./gradlew assembleDebug             # APK em app/build/outputs/apk/debug/app-debug.apk
```

Ou abra a pasta no Android Studio depois dos dois primeiros comandos e use *Run*. Para outras
engines/ABIs: `-Pdoomforge.engines=prboomplus -Pdoomforge.abis=arm64-v8a,armeabi-v7a`.

## Compilar pelo GitHub Actions (sem instalar nada)

1. Crie um repositório e suba esta pasta (`git init && git add . && git commit && git push`).
2. Aba **Actions → Build APK → Run workflow** (ou basta dar push em `main`).
3. Ao terminar, baixe o artefato **DoomForge-debug-apk** (zip com o `.apk`).

## Instalar e testar

1. Copie o APK ao celular e instale (permita "instalar apps desconhecidos"), ou `adb install -r app-debug.apk`.
2. Abra o DoomForge → aba **JOGO** → **Importar arquivos** e escolha seus IWADs (`doom2.wad` etc.).
   Os arquivos são copiados para `Android/data/com.doomforge.launcher/files/iwads/`
   (Scoped Storage: sem permissões especiais).
3. Aba **MODS**: importe PWAD/PK3/DEH/BEX, marque e arraste pelo `≡` para ordenar.
4. Aba **ENGINE** (PrBoom+ vem selecionada) → **▶ JOGAR**.

Freedoom (livre) serve para testar sem IWAD comercial: https://freedoom.github.io

Sem controles virtuais ainda: use um gamepad/teclado Bluetooth (o SDL mapeia). Toque e UI de jogo
são a Fase 2.

## Pontos que merecem atenção

- **Licenças:** PrBoom+/SDL2 etc. são GPL/zlib. Distribuir o APK exige oferecer o código-fonte.
  Zandronum tem licença própria. Os IWADs comerciais **não** são distribuídos pelo app.
- **PrBoom+ sem OpenGL:** o modo GL dele usa OpenGL desktop + GLU, inexistente no Android.
  Renderizador = Software.
- **DelphiDoom** é escrito em Pascal: é a engine de maior risco (exige cross-compilador FPC).
- Argumentos de renderizador do GZDoom/LZDoom/Zandronum no registro estão marcados *a validar*.

## Roadmap

- **Fase 2:** controles virtuais (overlay sobre a `SDLSurface`, editor de layout, gamepad), giroscópio.
- **Fase 3:** demais engines (uma `engines/<id>.cmake` cada), validar argumentos e renderizadores.
- **Fase 4:** multiplayer, polimento, assinatura de release.
