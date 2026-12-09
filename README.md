# DPG CAD: bản cập nhật

Nhánh này chỉ chứa thông tin các bản phát hành của DPG CAD. Nó không chứa mã nguồn TMS hay DPG CAD, và không gộp vào `main` hay `dev`.

## Cấu trúc

- `latest.json`: bản mới nhất, gồm phiên bản, link tải, kích thước và mã SHA-256 của từng tệp.
- `vX.Y.Z/RELEASE-NOTES.txt`: nội dung thay đổi của từng bản.
- `vX.Y.Z/SHA256SUMS.txt`: mã kiểm tra của các tệp cài.

## Tệp cài nằm ở đâu

Tệp cài không được commit vào git, để repo không phình to. Chúng được gắn vào GitHub Release của repo này, tag `dpg-cad-vX.Y.Z`:

- `DPG-CAD-VX.Y.Z-Windows-x64.msi`: bộ cài.
- `DPG-CAD-VX.Y.Z-Windows-x64-Portable.zip`: bản chạy không cần cài.

## Kiểm tra tệp tải về

Trong PowerShell, chạy lệnh sau rồi so kết quả với `SHA256SUMS.txt`:

```powershell
(Get-FileHash .\DPG-CAD-V0.25.3-Windows-x64.msi -Algorithm SHA256).Hash.ToLower()
```

Các bộ cài chưa được ký số, nên SmartScreen và DPG-Agent có thể gắn cờ "chưa ký".
