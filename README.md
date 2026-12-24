# QPay · Wallet prototype

A PHP and MySQL prototype for exploring how people register for a wallet and review transfers in Arabic. The demo uses fictional details and local records. No money moves through a payment network.

## Explore the workflow

| Step | Code |
| --- | --- |
| Complete a registration in stages | [Form](kyc_register.php) and [step validation](api/register_step_val.php) |
| Submit the draft for review | [Registration handler](api/register_submit.php) and [admin dashboard](admin_dashboard.php) |
| Review recent activity | [Wallet dashboard](dashboard.php) and [transaction feed](api/transactions_feed.php) |
| Export a date range | [Report query](api/admin_reports.php) and [CSV export](api/admin_reports_export.php) |

## Fictional test images

Use these two illustrations when trying the upload controls. Keep personal documents, portraits, real PINs and payment details out of this demo.

<img src="examples/demo-document.png" width="135" alt="Demo sailboat for the document input"> <img src="examples/demo-avatar.png" width="135" alt="Demo robot for the portrait input">

## Local setup

Use PHP 8.2 with `pdo_mysql` and `fileinfo`, and an isolated local MySQL instance. Set `DB_USER` and `DB_PASS` in the server environment. The [database initializer](includes/db.php) creates `qpay_db` and its tables, so the local account must be able to create that database.

```sh
php -S 127.0.0.1:8080
```

Open `http://127.0.0.1:8080/kyc_register.php` and use the files in [examples](examples). The upload directory is ignored by Git. Keep this prototype on a local machine.

## بالعربية

نموذج تجريبي لمحفظة إلكترونية بواجهة عربية. يوضّح التسجيل على مراحل ومراجعة الطلبات وعرض الحركات والتقارير. استخدم رسمة القارب والروبوت لتجربة رفع الصور، وبيانات وهمية فقط.

[More projects by HAMZA ABUSERRIYA](https://github.com/realhamzaa)
