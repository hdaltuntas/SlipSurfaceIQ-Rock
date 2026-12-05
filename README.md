# SlipSurfaceIQ Rock

Bağımsız, yerel **Python / PySide6** geoteknik mühendislik masaüstü uygulaması (**Kaya Kütlesi** · Nordic Dark · TR / EN).

Standalone native **Python / PySide6** geotechnical desktop application (**Rock Mass**).

---

## Özellikler / Features

- **Mühendislik Motoru**: Genelleştirilmiş Hoek–Brown, GSI, Mohr–Coulomb ve laboratuvar uyumu (Generalized Hoek–Brown, GSI, Mohr–Coulomb and laboratory fitting).
- **Gömülü İnteraktif Grafikler**: PySide6 içine doğrudan gömülü Matplotlib (`FigureCanvasQTAgg`) ile yakınlaştırma, kaydırma, sıfırlama, canlı koordinat okuma ve PNG kaydı.
- **Parametrik ve Güvenilirlik Çalışması**: OAT, LHS ve Monte Carlo örneklemesi, ilerleme çubuğu, tornado/histogram/saçılım grafikleri ve CSV/XLSX dışa aktarma.
- **Raporlama ve Proje Dosyaları**: Tek tıkla **PDF**, **HTML** ve **DOCX** hesap raporu dışa aktarma; `.rock` / `.json` proje kaydetme ve açma.
- **Arayüz**: Sadece **Nordic Dark** tasarım dili ve canlı **Türkçe / English** dil geçişi.

---

## Ekran Görüntüleri / Screenshots

| Özet ve KPI Kartları | İnteraktif Grafikler |
| --- | --- |
| ![Summary](docs/screenshots/rock-summary-dark.png) | ![Chart](docs/screenshots/rock-chart-dark.png) |

---

## Kurulum ve Çalıştırma / Install & Run

```bash
python -m pip install -r requirements.txt
python main.py
```

Diğer komutlar:

```bash
python main.py --lang en
python main.py gui project.rock
python -m rock_app
python main.py example -o demo.rock
python main.py --lang tr run demo.rock -o rapor.pdf
```

---

## Testler / Tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
ruff check main.py rock_app/ui rock_app/cli.py tests/test_ui.py scripts
```

---

## Lisans / License

Copyright © 2026 **Hasan Deniz Altuntaş**.
Özgün kaynak kodu **GNU Affero General Public License, Version 3 only (`AGPL-3.0-only`)** ile lisanslanmıştır. Bkz. [LICENSE](LICENSE), [NOTICE](NOTICE) ve [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
