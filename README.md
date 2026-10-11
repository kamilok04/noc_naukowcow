# Szachy, co są od zera budowane

Projekt realizowany w ramach wykładu _Działający program bez systemu operacyjnego? Zobacz, jak w praktyce wygląda programowanie w UEFI_ prowadzonego w trakcie Nocy Naukowców Politechniki Śląskiej 2026. 

[Link do wykładu](doc/main.pdf)

## Co to?
Implementacja gry w szachy, która jest:
- rozruchowa: potrzebny jest tylko dysk USB i komputer z UEFI,
- graficzna: zawiera kompletne GUI obsługiwane myszą,
- sieciowa: pozwala na grę w sieci lokalnej,
- prosta: od kodu źródłowego do maszyny wirtualnej za pomocą jednego skryptu.

<center><img src="doc/img/dev2.png" width="300px"></center>
<center><img src="doc/img/dev8.png" width="300px"></center>
<center><img src="doc/img/dev9.png" width="480px"></center>
<center><img src="doc/img/dev19.png" width="480px"></center>

## Budowanie

Na ten moment potrzebny będzie system Linux albo środowisko okołolinuxowe (WSL, MSYS2, maszyna wirtualna, ...)

**Wymagane narzędzia**:
- `nasm`, oczywiście,
- `cmake`,
- `mkisofs`.


**Kroki budowania:**
1. Trzeba pobrać kod źródłowy i umieścić go w wybranym przez siebie folderze:
    ```
    git clone https://github.com/kamilok04/noc_naukowcow
    cd noc_naukowcow
    ```

1. Przygotuj konfigurację projektu CMake:
    ```
    cmake -S . -B build
    ```
    Zostanie utworzony folder `build` zawierający automatycznie wygenerowane pliki Makefile.

1. Zbuduj projekt:

    Zależnie od potrzeb, można albo zbudować obraz w celu "wypalenia":
    ```
    cmake --build build --target compile_system
    ```
    lub uruchomić maszynę wirtalną z nowo utworzonym obrazem (jeśli używasz QEMU, przeczytaj instrukcję poniżej!)
    ```
    cmake --build build --target run_host
    ```
    Jeśli chcesz uruchomić dwie maszyny w celu sprawdzenia gry przez sieć, użyj targetu `run_both`.

Jeśli zmieniasz konfigurację CMake, pamiętaj o zastosowaniu wprowadzonych zmian: `cmake -S . -B build`



### Emulacja w QEMU: dodatkowe kroki

*Uwaga*: przy wyborze emulacji w QEMU należy zbudować własny obraz UEFI, który zawiera sterowniki dla myszy. Na szczęście wszystkie potrzebne pliki już istnieją.
Konfiguracja jest rozsądnie łatwa:

1. Należy sklonować repozytorium EDK2:

    ```bash
    git clone https://github.com/tianocore/edk2.git
    cd edk2
    git submodule update --init
    cd ..
    ```

    Ten krok zajmie około 10 minut.

1. Trzeba zadeklarować, że chce się dodatkowych sterowników:

   - Znajdź plik `OvmfPkg/OvmfPkgX64.dsc`, a w nim sekcję `[Components]`. Tam dopisz wiersz (wsród wielu podobnych importów):

   ```txt
   MdeModulePkg/Bus/Usb/UsbMouseDxe/UsbMouseDxe.inf
   ```

   - Znajdź plik `OvmfPkg/OvmfPkgX64.fdf`, a w nim sekcję `[FX.DXEFV]`. Dopisz wiersz:

   ```txt
   INI MdeModulePkg/Bus/Usb/UsbMouseDxe/UsbMouseDxe.inf
   ```

1. Zainstaluj zależności, jeśli ich nie masz:

    ```bash
    sudo apt install build-essential uuid-dev iasl git nasm python3-distutils
    ```

    (czy inny menedżer paczek)

1. Zbuduj wstępną konfigurację:

    ```bash
    make -c BuildTools
    . edksetup.sh
    ```

1. Zbuduj właściwą konfigurację:

    ```bash
    build -p OvmfPkg/OvmfPkgX64.dsc -a X64 -t GCC -b RELEASE
    ```

Przy odrobinie szczęścia plik pojawi się jako `Build/OvmfX64/RELEASE_GCC/FV/OVMF.fd`. Można go już używać do zabawy :)
