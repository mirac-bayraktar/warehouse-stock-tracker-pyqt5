# Warehouse Stock Tracker (PyQt5 + SQLite)

A desktop app for tracking cable reels and materials in the warehouse of a telecom infrastructure subcontractor. I built it in 2024 to replace manual stock lists. It records what comes in, what goes out to which crew and project, and what is left, down to each individual cable reel.

![Main window](docs/screenshot.png)

*The screenshot uses the demo database, so all reel numbers, waybills, crews and projects are fictional.*

## What it does

- **Goods in:** every delivery is recorded with its waybill number, date, quantity, unit and location. Cables are tracked **per reel number**. Unit-price item codes (poz numbers) are filled in automatically.
- **Goods out:** material issued to a field crew is recorded with project name, sketch number, date and progress-payment status (paid / not paid).
- **Transfers:** shipments to another depot are kept separate from field usage, so "used" and "transferred" never get mixed.
- **Live stock:** received, used, transferred and remaining quantities update with every movement.
- **Usage history:** for each reel or item you can see every movement (who, when, which project, which sketch), with GIS IDs and payment status that can be edited later.
- **Filters:** by material type, material, location or reel number, plus an "in stock only" view.
- **Stock count:** record physical count results next to system stock.
- **Excel export** of any list.
- **Crews and locations** are managed from inside the app.

## Run it

```bash
pip install -r requirements.txt
python main.py
```

The app opens with the demo database `urunler.db`. Delete that file to start empty, and the app will create a new one.

> The interface is in Turkish, the language of the team that used it.

## Tech

Python · PyQt5 (Qt Designer `.ui` files) · SQLite · pandas (Excel export)

---

**Türkçe:** Telekom altyapı alt yüklenicisinin deposu için yazdığım stok takip programı. Makara bazında kablo takibi, ekip/proje/kroki bazında malzeme çıkışı, depolar arası sevk, hakediş durumu, sayım ve Excel'e aktarma özellikleri var. Depodaki veritabanı tamamen örnek veridir.

Need a tool like this for your inventory or field operations? **[Upwork profile](https://www.upwork.com/freelancers/miracautomation)**
