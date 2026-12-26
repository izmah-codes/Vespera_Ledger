# Vespera Ledger

A desktop banking app written in C++17 and Qt 6 Widgets. Every action (deposit, withdraw, transfer, interest, statement, password change) has its own page, with no pop-up dialogs. Accounts are stored offline in a text file.

## Features

- Saving and Current accounts (numbers like `S-1001`, `C-1002`)
- Deposit, withdraw and transfer, with receipts
- Saving account: Rs 1,000 minimum balance, 5% yearly interest paid once a month
- Current account: Rs 2,000 overdraft
- Dashboard with balance, last action, balance trend and recent transactions
- Full statement with search and filter
- Account locks after 3 wrong passwords; recovery with account number and CNIC
- Animated interface drawn with `QPainter` (no external icon or chart libraries)
- Money stored as whole paisa (`long long`), so there are no rounding errors

## Run (Windows)

1. Download and extract the release zip.
2. Run the `.exe` inside the folder.

The app creates `bankdata.txt` next to the exe on first launch. Delete it to reset all accounts.

## Build

Requirements: Qt 6 (Widgets), CMake 3.16+, a C++17 compiler such as MinGW.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Or open `CMakeLists.txt` in Qt Creator, choose a Qt 6 kit, set the build to Release and press Ctrl+B.

To package for Windows, run `windeployqt --release --compiler-runtime` on the built exe.

## Files

- `main.cpp`: entry point
- `mainwindow.h/.cpp`: all pages
- `widgets.h/.cpp`: custom drawn widgets
- `bank.h/.cpp`: bank logic and file storage (no Qt)

## Note

This is a learning project, not real banking software. Passwords use a salted FNV-1a hash and the data file is not encrypted, so do not use real money or real ID numbers.