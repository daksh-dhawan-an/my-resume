# Daksh Dhawan — Static Resume Website

A responsive DevOps & Cloud Engineering resume website hosted as a static site on **Amazon S3** (`ap-southeast-2`), featuring a dark/light theme toggle, interactive skill filters, one-click copy-email button, custom 404 page, and a phone-redacted single-page PDF resume.

**Live Site:** [http://daksh-dhawan-resume.s3-website-ap-southeast-2.amazonaws.com](http://daksh-dhawan-resume.s3-website-ap-southeast-2.amazonaws.com)

## Repository Structure

```text
my-resume/
├── site/
│   ├── index.html                # Main static resume website (phone number omitted)
│   ├── styles.css                # Dark/light theme styles, responsive layout & print CSS
│   ├── script.js                 # Theme toggle, mobile nav, skill filters & copy email
│   ├── error.html                # Custom 404 error page for S3 static website hosting
│   ├── favicon.svg               # SVG monogram favicon
│   └── Daksh_Dhawan_Resume.pdf   # Phone-redacted single-page A4 resume PDF
├── infra/
│   ├── bucket-policy.json        # Read-only public s3:GetObject bucket policy
│   └── website-config.json       # S3 static website hosting config (index & error docs)
├── print-resume.html             # HTML source used to generate the downloadable PDF
├── .gitignore
└── README.md
```

## Local Preview

Open `site/index.html` in a browser or serve it locally:

```powershell
python -m http.server 8080 --directory .\site
```

## Regenerating the PDF Resume

After editing `print-resume.html`, regenerate `site/Daksh_Dhawan_Resume.pdf` using headless Chrome:

```powershell
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$src = "file:///$((Resolve-Path .\print-resume.html).Path -replace '\\','/')"
$dst = "$((Resolve-Path .\site).Path)\Daksh_Dhawan_Resume.pdf"
Start-Process -FilePath $chrome -ArgumentList "--headless=new","--disable-gpu","--no-pdf-header-footer","--print-to-pdf=$dst",$src -Wait -NoNewWindow
```

## Deploying to Amazon S3

### First-Time Bucket Setup

```powershell
$bucket  = "daksh-dhawan-resume"
$region  = "ap-southeast-2"
$profile = "daksh-dhawan"

# 1. Create the bucket
aws s3api create-bucket --bucket $bucket --region $region --profile $profile `
  --create-bucket-configuration LocationConstraint=$region

# 2. Allow public bucket policy (keep ACLs blocked)
aws s3api put-public-access-block --bucket $bucket --region $region --profile $profile `
  --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=false,RestrictPublicBuckets=false"

# 3. Enable static website hosting
aws s3api put-bucket-website --bucket $bucket --region $region --profile $profile `
  --website-configuration file://infra/website-config.json

# 4. Attach read-only public bucket policy
aws s3api put-bucket-policy --bucket $bucket --region $region --profile $profile `
  --policy file://infra/bucket-policy.json
```

### Sync Site Updates

```powershell
aws s3 sync .\site "s3://daksh-dhawan-resume" --delete --region ap-southeast-2 --profile daksh-dhawan
```

## Privacy Note

For public hosting, personal phone contact details are intentionally omitted from `site/index.html`, `print-resume.html`, and `site/Daksh_Dhawan_Resume.pdf`.
