# Cap — Raw Notes

**Date:** 11 April 2026
**IP:** 10.129.29.180
**OS:** Linux
**Difficulty:** Easy

## Live Notes
- 3 porte aperte: 21, 22, 80
- Web app: Security Dashboard su Gunicorn
- /data/[id] vulnerabile a IDOR
- /data/0 contiene PCAP di altro utente
- Wireshark filtro ftp → credenziali in chiaro
- USER: nathan / PASS: Buck3tH4TF0RM3!
- SSH con stesse credenziali → accesso
- getcap → python3 ha cap_setuid
- os.setuid(0) → root

## Result
PWNED — 11 April 2026
Time: ~2 hours
