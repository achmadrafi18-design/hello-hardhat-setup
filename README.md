# Bukti Setup: Remix IDE + Hardhat 3 (WSL2)

| | |
|---|---|
| Nama | Ferdian Dwi Ditama |
| NIM | 2313000004 |

Dikerjakan di laptop bersama milik rekan praktikum, dalam folder terpisah `~/blockchain-lab-ferdian/`.

## 1. Nama dan NIM
Lihat tabel di atas.

## 2. `wsl --list --verbose`
![wsl --list --verbose](bukti/screenshot/wsl-list.png)

## 3. Versi Node.js dan npm
```
$ node --version
v22.23.5
$ npm --version
10.9.9
```

## 4–5. `npx hardhat compile` dan `npx hardhat test`
```
Compiled 3 Solidity files with solc 0.8.39 (evm target: osaka)

Running Solidity tests
  contracts/Counter.t.sol:CounterTest
    ✔ test_InitialValue()
    ✔ test_IncByZero()
    ✔ testFuzz_Inc(uint8) (runs: 256)

Running node:test tests
  Counter
    ✔ Should emit the Increment event when calling the inc() function
    ✔ The sum of the Increment events should match the current value

5 passing (3 solidity, 2 nodejs)
```
![compile, test, pwd, VS Code WSL](bukti/screenshot/f-compile-test.png)

## 6. Contract berhasil di-deploy pada Remix VM
![Deploy di Remix VM](bukti/screenshot/f-remix-deploy.png)

## 7. `setMessage()` dan nilai `message` terbaru
`setMessage("Halo dari Ferdian")` berhasil dan `message` berubah menjadi `Halo dari Ferdian`.

![setMessage dan message](bukti/screenshot/f-remix-setmessage.png)

## 8. Lokasi folder proyek
```
$ pwd
/home/rafi/blockchain-lab-ferdian/hello-hardhat
```
VS Code terhubung ke WSL (`WSL: Ubuntu` di pojok kiri bawah, terlihat pada screenshot butir 4–5).

## 9. Kendala dan penyelesaian
**Kendala:** perintah `wsl --list --verbose` dijalankan di terminal Ubuntu sehingga muncul `Command 'wsl' not found`.
**Penyelesaian:** `wsl` adalah perintah Windows, jadi perintah itu dijalankan ulang di PowerShell dan berhasil menampilkan Ubuntu versi 2. Saran `sudo apt install wsl` tidak diikuti karena tidak diperlukan.

## Checklist
- [x] `wsl --list --verbose` → Ubuntu versi 2
- [x] Proyek di `/home/...`, bukan `/mnt/c/...`
- [x] Node ≥ v22.13.0, npm berjalan
- [x] VS Code `WSL: Ubuntu`
- [x] `npx hardhat compile` dan `npx hardhat test` berhasil
- [x] Remix: compile, deploy ke Remix VM, `setMessage` sukses
- [x] `contracts/HelloBlockchain.sol` tersimpan di proyek Hardhat

Tidak ada private key, seed phrase, atau token di repo ini.