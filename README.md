# DPG CAD: báº£n cáº­p nháº­t

NhÃ¡nh nÃ y chá»‰ chá»©a thÃ´ng tin cÃ¡c báº£n phÃ¡t hÃ nh cá»§a DPG CAD. NÃ³ khÃ´ng chá»©a mÃ£ nguá»“n TMS hay DPG CAD, vÃ  khÃ´ng gá»™p vÃ o `main` hay `dev`.

## Cáº¥u trÃºc

- `latest.json`: báº£n má»›i nháº¥t, gá»“m phiÃªn báº£n, link táº£i, kÃ­ch thÆ°á»›c vÃ  mÃ£ SHA-256 cá»§a tá»«ng tá»‡p.
- `vX.Y.Z/RELEASE-NOTES.txt`: ná»™i dung thay Ä‘á»•i cá»§a tá»«ng báº£n.
- `vX.Y.Z/SHA256SUMS.txt`: mÃ£ kiá»ƒm tra cá»§a cÃ¡c tá»‡p cÃ i.

## Tá»‡p cÃ i náº±m á»Ÿ Ä‘Ã¢u

Tá»‡p cÃ i khÃ´ng Ä‘Æ°á»£c commit vÃ o git, Ä‘á»ƒ repo khÃ´ng phÃ¬nh to. ChÃºng Ä‘Æ°á»£c gáº¯n vÃ o GitHub Release cá»§a repo nÃ y, tag `dpg-cad-vX.Y.Z`:

- `DPG-CAD-VX.Y.Z-Windows-x64.msi`: bá»™ cÃ i.
- `DPG-CAD-VX.Y.Z-Windows-x64-Portable.zip`: báº£n cháº¡y khÃ´ng cáº§n cÃ i.

## Kiá»ƒm tra tá»‡p táº£i vá»

Trong PowerShell, cháº¡y lá»‡nh sau rá»“i so káº¿t quáº£ vá»›i `SHA256SUMS.txt`:

```powershell
(Get-FileHash .\DPG-CAD-V0.29.0-Windows-x64.msi -Algorithm SHA256).Hash.ToLower()
```

CÃ¡c bá»™ cÃ i chÆ°a Ä‘Æ°á»£c kÃ½ sá»‘, nÃªn SmartScreen vÃ  DPG-Agent cÃ³ thá»ƒ gáº¯n cá» "chÆ°a kÃ½".
