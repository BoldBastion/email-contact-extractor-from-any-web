[Email Contact Extractor From Any Web](https://apify.com/easyapi/email-contact-extractor-from-any-web?fpr=data)

# 📧 Email & Contact Info Extractor

## 🎯 Purpose

A powerful web scraper that extracts emails, phone numbers, and social media links from any website. Perfect for lead generation, market research, and contact discovery.

## ✨ Features

- 🔍 Deep crawling with configurable depth
- 📧 Advanced email pattern recognition
- 📱 Phone number extraction
- 🌐 Social media profile detection
- 🔄 Smart retry mechanism
- 🛡️ Built-in proxy support
- 🚀 High performance and reliability
- 🎯 Domain-specific crawling
- 🧹 Automatic deduplication
- 📊 Structured output format

## 💡 Use Cases

- Lead generation for sales teams
- Marketing research and outreach
- Business contact database building
- Competitor analysis
- Customer contact verification
- Professional networking

## ⚙️ Technical Details

- Supports various email formats including obfuscated ones
- Intelligent crawling with rate limiting
- Memory-efficient processing
- Automatic retry on failures

## 🚫 Limitations

- Respects robots.txt
- Maximum crawl depth of 5 levels
- Only crawls within the same domain
- Some websites may block automated access

## 💡 Tips

- Start with specific pages rather than homepages for better results
- Use proxy configuration for better success rates
- Adjust maxDepth based on website structure
- Consider rate limiting for larger websites

### Input Example

A full explanation of an input example in JSON.

```
{
    "urls": [
        "https://www.bbb.org/search?find_country=USA&find_entity=50544-000&find_id=4847_19000&find_latlng=40.762801%2C-73.977818&find_loc=New+York%2C+NY&find_text=Restaurants&find_type=Category&page=1&touched=10"
    ],
    "maxItems": 10
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "url": "https://www.bbb.org/search?find_country=USA&find_entity=50544-000&find_id=4847_19000&find_latlng=40.762801%2C-73.977818&find_loc=New+York%2C+NY&find_text=Restaurants&find_type=Category&page=1&touched=10",
        "emails": [
            "inquiry@newyork.bbb.org",
            "lfenton@newyork.bbb.org",
            "longislandbbb@newyork.bbb.org",
            "media@newyork.bbb.org",
            "mhinquiries@newyork.bbb.org",
            "abudhwani@newyork.bbb.org",
            "kpiereth-heenan@newyork.bbb.org"
        ],
        "contactInfo": {
            "phones": [
                "21848388897",
                "1632730786749",
                "202501210101",
                "202501230101",
                "(850) 359-9121",
                "(212) 889-0905",
                "(212) 246-3332",
                "(212) 581-4242",
                "(212) 333-7788",
                "(212) 397-1963",
                "(212) 582-5882",
                "(212) 593-2281",
                "(212) 888-3777",
                "(212) 957-8020",
                "(212) 757-3000",
                "(212) 765-1840",
                "(212) 228-3585",
                "(212) 333-4333",
                "(212) 533-6200",
                "(212) 477-4912",
                "(212) 358-2828",
                "2072066693500",
                "+1-850-359-9121",
                "+1-212-889-0905",
                "+1-212-246-3332",
                "+1-212-581-4242",
                "+1-212-333-7788",
                "+1-212-397-1963",
                "+1-212-582-5882",
                "+1-212-593-2281",
                "+1-212-888-3777",
                "+1-212-957-8020",
                "+1-212-757-3000",
                "+1-212-765-1840",
                "+1-212-228-3585",
                "+1-212-333-4333",
                "1241717689176"
            ],
            "socialMedia": {
                "facebook": "https://www.facebook.com/BetterBusinessBureau",
                "twitter": "https://twitter.com/bbb_us",
                "linkedin": "https://www.linkedin.com/company/better-business-bureau",
                "instagram": "https://www.instagram.com/betterbusinessbureau_/"
            },
            "contactPages": []
        },
        "links": [
            "https://www.bbb.org/",
            "https://www.bbb.org/all/business-resources",
            "https://www.bbb.org/account/register",
            "https://www.bbb.org/get-a-quote",
            "https://www.bbb.org/leave-a-review",
            "https://www.bbb.org/file-a-complaint",
            "https://www.bbb.org/scamtracker",
            "https://www.bbb.org/get-accredited",
            "https://www.bbb.org/all/consumer-resources",
            "https://www.bbb.org/all/employment",
            "https://www.bbb.org/bbb-directory",
            "https://www.bbb.org/us/news",
            "https://www.bbb.org/get-listed",
            "https://www.bbb.org/search?find_country=USA&find_entity=50544-000&find_id=4847_19000&find_latlng=40.762801%2C-73.977818&find_loc=New+York%2C+NY&find_text=Restaurants&find_type=Category&page=1&touched=10",
            "https://www.bbb.org/search?find_country=USA&find_entity=50544-000&find_id=4847_19000&find_latlng=40.762801%2C-73.977818&find_loc=New+York%2C+NY&find_text=Restaurants&find_type=Category&page=2&touched=10",
            "https://www.bbb.org/search?find_country=USA&find_entity=50544-000&find_id=4847_19000&find_latlng=40.762801%2C-73.977818&find_loc=New+York%2C+NY&find_text=Restaurants&find_type=Category&page=15&touched=10",
            "https://www.bbb.org/all/bbb-accreditation-standards",
            "https://www.bbb.org/overview-of-bbb-ratings",
            "https://bbbprograms.org/programs/all-programs/bbb-autoline",
            "https://signup.e2ma.net/signup/1900156/1902645",
            "https://bbbprograms.org/programs/all-programs/dpf",
            "https://bbbprograms.org/programs/all-programs/GlobalPrivacyDivision/CrossBorderPrivacyRules",
            "https://www.bbbmarketplacetrust.org/",
            "https://give.org/",
            "https://www.bbbprograms.org/",
            "https://www.facebook.com/BetterBusinessBureau",
            "https://twitter.com/bbb_us",
            "https://www.linkedin.com/company/better-business-bureau",
            "https://www.youtube.com/channel/UC4pBnbGxCYs8R-NHXWbGWZw",
            "https://www.instagram.com/betterbusinessbureau_/"
        ],
        "timestamp": "2025-01-25T01:26:03.825Z"
    },
    ...
]
```

## Related Actors

- 📧 [Discover & Verify Professional Emails](https://apify.com/easyapi/discover-verify-professional-emails) - Discover and verify professional email addresses instantly with smart pattern generation and comprehensive verification checks.
- 📧 [YouTube Email Scraper](https://apify.com/easyapi/youtube-email-scraper) - Effortlessly scrape email addresses from YouTube channel descriptions for influencer marketing and partnership outreach.
- 📧 [Twitter Email Scraper](https://apify.com/easyapi/twitter-email-scraper) - Find Twitter users matching your keywords and specific email domains for lead generation and targeted outreach.
- 📧 [Facebook Email Scraper](https://apify.com/easyapi/facebook-email-scraper) - Extract email addresses from Facebook profiles and pages for lead generation and community building.
- 📧 [TikTok Email Scraper](https://apify.com/easyapi/tiktok-email-scraper) - Find TikTok creators matching your keywords and specific email domains for influencer marketing.
- 📧 [Instagram Email Scraper](https://apify.com/easyapi/instagram-email-scraper) - Find Instagram users matching your keywords and specific email domains for influencer marketing.
- 📧 [LinkedIn Email Scraper](https://apify.com/easyapi/linkedin-email-scraper) - Find professionals matching your keywords and specific email domains for B2B outreach campaigns.
- 📧 [Snapchat Email Scraper](https://apify.com/easyapi/snapchat-email-scraper) - Find Snapchat users matching your keywords for social media outreach and collaboration opportunities.
- 📧 [Telegram Email Scraper](https://apify.com/easyapi/telegram-email-scraper) - Extract email addresses from Telegram profiles, channels and groups for community outreach.
- 🔍 [Username Availability Checker](https://apify.com/easyapi/username-availability-checker) - Check username availability across 80+ platforms including social media sites.
- 📱 [All-in-One Social Media Phone Number Scraper](https://apify.com/easyapi/all-in-one-social-media-phone-number-scraper) - Discover phone numbers across 30+ social platforms for lead generation.
- 📧 [All-in-One Social Media Email Scraper](https://apify.com/easyapi/all-in-one-social-media-email-scraper) - Discover emails across 30+ social platforms for networking and marketing efforts.
- 🔍 [BBB Business Directory Scraper](https://apify.com/easyapi/bbb-business-directory-scraper) - Scrape business listings including company details and contact information from BBB.org.
- 🏥 [WebMD Doctor Scraper](https://apify.com/easyapi/webmd-doctor-scraper) - Extract doctor profiles including contact details and practice information from WebMD.
- 🏥 [Practo Doctor Scraper](https://apify.com/easyapi/practo-doctor-scraper) - Scrape detailed doctor information including contact details and practice information from Practo.com.