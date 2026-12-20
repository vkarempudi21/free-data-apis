# Free India and Malaysia data APIs

REST APIs for Indian banking, postal and tax data, Malaysian postcodes, payroll and e-Invoice codes, and styled QR codes. JSON over HTTPS, served from Cloudflare's edge network. Every API has a **free plan** on RapidAPI. Sign up there to get a key and copy ready-made code in curl, JavaScript, Python, PHP and more.

Each API also has a free website where you can browse the same data without code.

## India

| API | What it returns | Free website | API (free plan) |
|---|---|---|---|
| **IFSC code lookup** | Bank branch by IFSC: bank, branch, address, city, district, state, MICR, contact; list banks; list a bank's branches in a state | https://ifsc.quickcalcsfree.com | https://rapidapi.com/vasubabu/api/india-ifsc-code-lookup-api |
| **PIN code lookup** | Post offices, district, state and region for any 6-digit PIN code; list states and districts; PIN codes in a district | https://pincode.quickcalcsfree.com | https://rapidapi.com/vasubabu/api/india-pin-code-lookup-api |
| **HSN / SAC codes** | Search GST HSN and SAC codes by product or service; code details; chapters | https://hsn.quickcalcsfree.com | https://rapidapi.com/vasubabu/api/india-hsn-sac-code-api |

Endpoints:

- IFSC: `GET /ifsc/{ifsc}` · `GET /banks` · `GET /branches?bank=&state=`
- PIN code: `GET /pincode/{pincode}` · `GET /states` · `GET /district?state=&district=`
- HSN/SAC: `GET /search?q=` · `GET /code/{code}` · `GET /chapters`

## Malaysia

| API | What it returns | Free website | API (free plan) |
|---|---|---|---|
| **Postcode and MyKad** | Postcode → town and state (LHDN state codes), town search, address validation; MyKad (IC) parser: date of birth, age, gender, place of birth | https://poskod.quickcalcsfree.com | https://rapidapi.com/vasubabu/api/malaysia-postcode-and-mykad-api |
| **Payroll** | Full payslip: EPF, SOCSO, EIS and PCB/MTD; overtime under the Employment Act; pro-rated pay; public holidays and working days by state | https://gaji.quickcalcsfree.com | https://rapidapi.com/vasubabu/api/malaysia-payroll-api |
| **MSIC and e-Invoice codes** | Search MSIC 2008 industry codes; LHDN e-Invoice code tables (classification, tax types, units, states, countries); code validation | https://msic.quickcalcsfree.com | https://rapidapi.com/vasubabu/api/malaysia-msic-e-invoice-codes-api |

Endpoints:

- Postcode/MyKad: `GET /postcode/{postcode}` · `GET /postcode/search?q=` · `GET /states` · `GET /states/{state}` · `GET /validate-address` · `GET /mykad/{ic}` · `POST /mykad` · `GET /mykad/codes`
- Payroll: `GET|POST /payslip` · `GET /epf` · `GET /socso` · `GET /eis` · `GET|POST /pcb` · `GET /overtime` · `GET /prorate` · `GET /holidays` · `GET /working-days` · `GET /states` · `GET /tables/socso`
- MSIC / e-Invoice: `GET /msic/search?q=` · `GET /msic/{code}` · `GET /sections` · `GET /codes/{table}` · `GET /codes/{table}/{code}` · `GET /validate`

## QR codes

| API | What it returns | Free website | API (free plan) |
|---|---|---|---|
| **Styled QR code generator** | PNG or SVG QR codes with colours, gradients, dot and corner styles and a logo; URL, Wi-Fi, vCard, UPI, email, SMS and more content types | https://qr.quickcalcsfree.com | https://rapidapi.com/vasubabu/api/styled-qr-code-generator-api2 |

Endpoints: `GET /qr` · `POST /qr` · `GET /payload` · `GET /options`

## How to call an API

1. Open the API's RapidAPI page above and subscribe to the free **Basic** plan.
2. Copy your key and the code snippet for your language from the *Endpoints* tab.
3. Send the `x-rapidapi-key` and `x-rapidapi-host` headers with each request.

## Free calculator widgets

Embeddable salary, loan and investment calculators for websites and blogs: see [free-calculator-widgets](https://github.com/vkarempudi21/free-calculator-widgets).

## Data sources

Data comes from public datasets and official publications (for example the LHDN e-Invoice SDK code tables and the published EPF, SOCSO, EIS and PCB rules). Each website lists its sources and when the data was last updated.

## License

The documentation in this repository is MIT licensed. Use of the APIs is subject to RapidAPI's terms and the plan you choose.
