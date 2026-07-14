[Lawlibrary Scraper](https://apify.com/confidential_gnat/lawlibrary-scraper?fpr=data)

## Lawlibrary.ie Barrister Scraper

This actor scrapes barrister profiles from [lawlibrary.ie](https://www.lawlibrary.ie/find-a-barrister/), extracting comprehensive information about legal professionals in Ireland.

## Features

- Scrapes all barrister profiles from the Law Library of Ireland directory
- Extracts detailed professional information including contact details, qualifications, and practice areas
- Handles Cloudflare email protection to extract actual email addresses
- Uses proxy rotation to avoid blocking
- Exports data in multiple formats (JSON, CSV, Excel, HTML)

## Extracted Data

For each barrister profile, the actor extracts:

- **Name** - Full name and title
- **URL** - Profile page URL
- **Qualifications** - Academic and professional qualifications (e.g., B.B.L., LL.M., B.L.)
- **Areas of Practice** - Legal practice areas (array)
- **Phone** - Contact phone number
- **Address** - Office address
- **DX Number** - Document exchange number
- **Direct Professional Access** - Whether direct professional access is provided
- **Profile Image** - URL to professional photograph
- **Email** - Email address (decoded from Cloudflare protection)
- **Junior Counsel Year** - Year admitted as Junior Counsel (if applicable)

## Input

The actor accepts the following input parameters:

- **Start URLs** - List of URLs to begin scraping from. Default is the barrister search results page filtered by letter 'A'.

## Output

Example output:

```
{
  "url": "https://www.lawlibrary.ie/members/ms-mary-catherine-durcan-bl/",
  "name": "Mary Catherine Durcan BL",
  "qualifications": "B.B.L.; LL.M.; B.L.",
  "areasOfPractice": ["General Practice"],
  "phone": "Mobile",
  "address": "Law Library Four Courts Dublin 7 Dublin",
  "dxNumber": "811120",
  "directProfessionalAccess": "Provided",
  "profileImage": "https://feeds.barofireland.ie/Barrister-Photos/118047-Mary-Catherine-Durcan.jpg",
  "email": "marycatherine.durcan@lawlibrary.ie",
  "juniorCounselYear": "2017"
}
```

## Support

For any issues contact: [https://www.fiverr.com/sellers/predictev/](https://www.fiverr.com/sellers/predictev/)

Or email: [predictev@gmail.com](mailto:predictev@gmail.com)