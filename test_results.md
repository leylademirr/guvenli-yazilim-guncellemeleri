# Test Sonuçları: Beklenen vs Bulgu
!pip install cryptography

Requirement already satisfied: cryptography in /usr/local/lib/python3.13/dist-packages (51.0.0)
Requirement already satisfied: cffi>=2.0.0 in /usr/local/lib/python3.13/dist-packages (from cryptography) (2.1.1)
Requirement already satisfied: pycparser in /usr/local/lib/python3.13/dist-packages (from cffi>=2.0.0->cryptography) (3.12)
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey
from cryptography.exceptions import InvalidSignature

INSTALLED_VERSION = (1, 2, 0)


def make_package(version, payload, private_key):
"""Sunucu: paketi imzalar."""
body = f"{version[0]}.{version[1]}.{version[2]}".encode() + b"|" + payload
return {"version": version, "payload": payload, "signature": private_key.sign(body)}


def verify_update(pkg, public_key, installed=INSTALLED_VERSION):
"""Uygulama: imzayı ve sürümü kontrol eder."""
v = pkg["version"]
body = f"{v[0]}.{v[1]}.{v[2]}".encode() + b"|" + pkg["payload"]
try:
public_key.verify(pkg["signature"], body)
except InvalidSignature:
return False, "REJECT: imza geçersiz"
if v <= installed:
return False, "REJECT: eski/aynı sürüm (rollback koruması)"
return True, "ACCEPT: imza geçerli, sürüm yeni"


def install(pkg, public_key):
ok, reason = verify_update(pkg, public_key)
if not ok:
return reason
return reason + " -> kuruldu"


good_key = Ed25519PrivateKey.generate()
pub = good_key.public_key()
fake_key = Ed25519PrivateKey.generate()

tests = []
tests.append(("1. Geçerli imzalı güncelleme (1.3.0)", "ACCEPT",
make_package((1, 3, 0), b"yeni-surum", good_key)))
bad = make_package((1, 3, 0), b"yeni-surum", good_key)
bad["payload"] = b"yeni-surum-BOZUK"
tests.append(("2. Bozulmuş dosya", "REJECT", bad))
tests.append(("3. Sahte anahtarla imzalı", "REJECT",
make_package((1, 3, 0), b"yeni-surum", fake_key)))
tests.append(("4. Eski sürüme düşürme (1.1.0)", "REJECT",
make_package((1, 1, 0), b"eski-surum", good_key)))

print("| Test | Beklenen | Bulgu | Sonuç |")
print("|---|---|---|---|")
tests.append(("5. Aynı sürüm tekrar (1.2.0)", "REJECT",
make_package((1, 2, 0), b"ayni", good_key)))
for name, expected, pkg in tests:
result = install(pkg, pub)
status = "GEÇTİ" if result.startswith(expected) else "KALDI"
print(f"| {name} | {expected} | {result} | {status} |")

# Test Sonuçları: Beklenen vs Bulgu

| Test | Beklenen | Bulgu | Sonuç |
|---|---|---|---|
| 1. Geçerli imzalı güncelleme (1.3.0) | ACCEPT | ACCEPT: imza geçerli, sürüm yeni -> kuruldu | GEÇTİ |
| 2. Bozulmuş dosya | REJECT | REJECT: imza geçersiz | GEÇTİ |
| 3. Sahte anahtarla imzalı | REJECT | REJECT: imza geçersiz | GEÇTİ |
| 4. Eski sürüme düşürme (1.1.0) | REJECT | REJECT: eski/aynı sürüm (rollback koruması) | GEÇTİ |
| 5. Aynı sürüm tekrar (1.2.0) | REJECT | REJECT: eski/aynı sürüm (rollback koruması) | GEÇTİ |
