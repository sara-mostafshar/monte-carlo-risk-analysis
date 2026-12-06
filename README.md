# Monte Carlo Risk Analysis – Is our contingency enough?

**▶ Use it free:** https://sara-mostafshar.github.io/monte-carlo-risk-analysis/ · **🎥 Video (3 min):** https://youtu.be/S6XUDV6LFCs

**📥 Sample Excel file:** [MC_Input_Template.xlsx](https://github.com/sara-mostafshar/monte-carlo-risk-analysis/raw/main/MC_Input_Template.xlsx) – a complete example project (fictional data) in the exact layout the tool expects. Open it to see what to fill in, then replace the values with your own.

A free, transparent Monte Carlo cost and schedule risk tool for project controllers and project managers. Upload your cost estimate and risk register and get, in seconds:

- P50 / P80 / P90 cost and finish dates
- Probability of staying within budget (BAC) and finishing on time
- Contingency needed to reach P80 vs contingency held
- Traffic lights, the top risk drivers with suggested actions, and a management summary
- Which estimate lines to firm up, and how much of the cost uncertainty comes from the estimate vs from risk events
- Export of all results to Excel

## How to use
1. Open the link and click **Try with sample project**, or download the Excel template (it contains the sample project). The page also explains the file layout under *What should my Excel file look like?*
2. Fill in three sheets: `Project`, `Cost_Estimate`, `Risk_Register`.
3. Upload the file and click **Run**.


## فارسی

<div dir="rtl">

**تحلیل ریسک مونت‌کارلو – آیا ذخیره‌ی احتیاطی ما کافی است؟** – ابزاری رایگان و شفاف برای تحلیل ریسک هزینه و زمان: برآورد هزینه و ثبت ریسک‌ها را آپلود کنید و هزینه و تاریخ پایان P50 / P80، احتمال ماندن در بودجه و زمان، ذخیره‌ی لازم، عوامل اصلی ریسک و یک خلاصه‌ی مدیریتی بگیرید.

**▶ نسخه‌ی فارسی ابزار (رایگان):** https://sara-mostafshar.github.io/monte-carlo-risk-analysis/?lang=fa

بالای صفحه با دکمه‌ی **English / فارسی** می‌توانید زبان را عوض کنید. در فایل Excel نمونه، در برگه‌ی Project سلول زرد بالا (F1) را روی «فارسی» بگذارید تا راهنما فارسی شود (نام ستون‌ها و پارامترها انگلیسی می‌ماند تا ابزار بتواند فایل را بخواند). فایل شما فقط در مرورگر خودتان خوانده می‌شود و پروژه‌ی نمونه فرضی است.

</div>

## Method
Triangular distributions for estimate lines and risk impacts, one occurrence draw per open risk shared by cost and schedule, working-day schedule offsets, Spearman rank correlation for drivers (risks and estimate lines), and each input's share of the cost variance. Optional: estimate correlation (one shared factor, Gaussian copula) and a time-related cost per working day of delay. With both options at 0, results are identical to earlier versions. The full method and thresholds are written on the page.

🔒 Runs entirely in your browser – your file is not uploaded anywhere. The sample project is fictional.

## What's new

**v2.2 – 6 Dec 2026**
- English / فارسی button at the top of the page. The whole tool, including the headline, management summary, driver explanations and chart labels, switches to Farsi (right-to-left). Your choice is remembered, and `?lang=fa` opens the Farsi version directly.
- The Excel template has a language cell (English / فارسی) on the Project sheet that switches the instructions. Column and parameter names stay in English so the tool can read the file.

**v2.1 – 20 Nov 2026**
- Default estimate correlation is now 0.3 (a more realistic cost range), with guidance on how to choose it
- Risks are modelled unless their Status is Closed (Active, Ongoing or blank are now included)
- Opportunities (negative cost or schedule impacts) are now modelled
- Clearer contingency light ("Size of contingency needed for P80"), with an explanation of where the traffic-light thresholds come from
- Range warning only shows when it is useful; the sensitivity chart shows a short note when nothing varies
- New Clear / start over button
- Excel template: input cells highlighted (yellow = your data, light blue = optional settings) and a note on every field explaining what to enter
- Every result was checked against an independent calculation and a set of known-answer tests

**v2.0 – Nov 2026**
- Estimate lines shown as cost drivers, optional estimate correlation and delay cost, sample Excel file

## Use the online version
Please use the online version for the latest tested release: https://sara-mostafshar.github.io/monte-carlo-risk-analysis/ – downloaded copies do not receive fixes and updates.

## License
Free to use, share and adapt under the [MIT License](LICENSE). Please keep the credit to Sara Mostafshar.

Built by [Sara Mostafshar](https://sara-mostafshar.github.io) · AI agents and free tools for project controllers and project managers
