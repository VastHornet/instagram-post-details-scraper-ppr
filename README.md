[Instagram Post Details Scraper Ppr](https://apify.com/powerful_bachelor/instagram-post-details-scraper-ppr?fpr=data)

![Instagram Tagged & Mentions Posts Scraper PPR](https://apify.com/actor-badge?actor=powerful_bachelor/instagram-post-details-scraper-ppr)

# 📸 Instagram Post Details Scraper - Extract Full Post Data from URLs

Scrape Instagram post details without coding. Extract captions, likes, comments, video URLs, engagement metrics, owner info, and more from any public Instagram post URL. Download data in JSON, CSV, Excel, HTML, or XML format.

## 🚀 What does Instagram Post Details Scraper do?

This Instagram Post Details Scraper allows you to **extract comprehensive data from any Instagram post by URL**. Simply provide one or more post URLs and get structured data back in minutes. Using this simple web scraping tool, you can get:

| 📝 Post Caption | 🔗 Post URL & Short Code |
| --- | --- |
| 👍 Like Count | 💬 Comment Count |
| 🎥 Video URL & Duration | 👀 Video View & Play Count |
| 📅 Post Date & Timestamp | 🖼️ Display URL & Thumbnail |
| 💰 Is Paid Partnership | 🤝 Is Affiliate Post |
| 📢 Is Advertisement | 🌟 Sponsor Users |
| 👤 Post Owner Info | 💬 Latest Comments |
| 📍 Location | 🏷️ Alt Text |

## 🤔 Why scrape Instagram post details?

Instagram post data provides valuable insights for businesses, marketers, and researchers:

- **Content Analysis**: Deep-dive into individual posts to understand what drives engagement
- **Influencer Research**: Analyze post performance metrics for influencer vetting and campaigns
- **Competitor Monitoring**: Track specific competitor posts and benchmark their engagement
- **Sentiment Analysis**: Extract captions and comments for customer feedback analysis
- **Brand Safety**: Check paid partnership labels, affiliate flags, and ad disclosures on posts
- **Market Research**: Gather post-level data to understand audience preferences and trends
- **AI Training**: Build labeled datasets of Instagram posts for machine learning models
- **Reporting & Analytics**: Pull post metrics into dashboards, spreadsheets, or custom reports

## 🛠️ How to scrape Instagram post details (Step-by-Step)

1. **Create a free Apify account** at [apify.com](https://apify.com/)
2. **Open Instagram Post Details Scraper** from the Apify Store
3. **Enter Instagram post URLs** - Add one or more post URLs (e.g., `https://www.instagram.com/p/Bq-mIJWgUAU/`)
4. **Click "Save & Start"** - Wait for the scraper to extract data
5. **Download your data** - Export in JSON, CSV, Excel, HTML, or XML format

## 🧾 Example input:

Simply provide a list of Instagram post URLs you want to extract data from.

```
{
    "postUrls": ["https://www.instagram.com/p/Bq-mIJWgUAU/"]
}
```

## 📊 Output Example

Each item will be a separate entry in the dataset. You can view the extracted data as an overview table or see all fields in different formats. Export them from the platform onto your computer or integrate with other apps directly.

```
{
    "post_id": "1927145376125632532",
    "short_code": "Bq-mIJWgUAU",
    "username": "google",
    "thumbnail_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-15/46235000_1964532230299395_5910423360180969851_n.jpg?stp=c0.126.1080.1080a_dst-jpg_e35_s640x640_sh0.08_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=103&_nc_ohc=dcSLZIduNMEQ7kNvgG_RUYs&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYAZSuKK0Y-rRI-GlCoikLHcUgSeMCZGkbLVhC8MX0M41g&oe=6771F6E4&_nc_sid=d885a2",
    "is_affiliate": false,
    "is_paid_partnership": false,
    "is_ad": false,
    "is_insights_as_brand": false,
    "is_caption_edited": true,
    "has_ranked_comments": false,
    "like_count": 2126,
    "comment_count": 95,
    "video_view_count": null,
    "video_play_count": null,
    "post_date": "2018-12-04T20:00:52.000Z",
    "display_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-15/46235000_1964532230299395_5910423360180969851_n.jpg?stp=dst-jpg_e15_fr_p1080x1080_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=103&_nc_ohc=dcSLZIduNMEQ7kNvgG_RUYs&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYBjmQ-8-7PyeUuIOcpbF-JUvfNo_3h1QVF7QzINQ4m7IA&oe=6771F6E4&_nc_sid=d885a2",
    "alt": "Photo shared by @hikeinlandempire on December 04, 2018 tagging @google, and @googlepixel. ಯಾವುದೇ ಫೋಟೋ ವಿವರಣೆ ಲಭ್ಯವಿಲ್ಲ..",
    "location": null,
    "caption": "Got this shot of @ill_profe at Mt. Rubidoux with my @googlepixel using #nightsight  And no, I'm not sponsored by @Google (but feel free to slide into my DM), I just like bragging to my iPhone friends 🤣  #nativeland: Tongva . . .  #nightphotography #nightshots #teampixel",
    "video_duration": null,
    "video_url": null,
    "sponsor_user": [],
    "upcoming_event": null,
    "owner": {
        "id": "2010716910",
        "username": "hikeinlandempire",
        "is_verified": false,
        "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/20065765_343080616126111_3682358977946976256_a.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=107&_nc_ohc=0rAgbjp6fK0Q7kNvgGZ3lKf&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYBwoScKoLmfkkeRV0FGzZechCs-y7O1Hae5pabyIh6DcA&oe=6771D250&_nc_sid=d885a2",
        "blocked_by_viewer": false,
        "restricted_by_viewer": null,
        "followed_by_viewer": false,
        "full_name": "",
        "has_blocked_viewer": false,
        "is_embeds_disabled": false,
        "is_private": false,
        "is_unpublished": false,
        "requested_by_viewer": false,
        "pass_tiering_recommendation": true,
        "edge_owner_to_timeline_media": {
            "count": 1125
        },
        "edge_followed_by": {
            "count": 14186
        }
    },
    "latest_comments": [
        {
            "id": "18022690880158902",
            "text": "🔥",
            "created_at": 1715116412,
            "did_report_as_spam": false,
            "owner": {
                "id": "144966546",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/438621124_1383359178998671_6092909666870954080_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=107&_nc_ohc=HN8kE42HWAAQ7kNvgFAngrh&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYDcEfLBap5C5PBS5njXyjrZTZBRpAISh_OS_Kz_H6qxxQ&oe=6771D477&_nc_sid=d885a2",
                "username": "jeanlucbattini"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 0
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "17904390209909615",
            "text": "Hii",
            "created_at": 1703263032,
            "did_report_as_spam": false,
            "owner": {
                "id": "62842439739",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/404043796_1545156989617702_2760613701731059346_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=110&_nc_ohc=fQPWaE1J3NgQ7kNvgHdebRd&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYB7P37g4KuOd2WCMyRoV9YISz7ti0DWxqeqCauJZUqETQ&oe=6771DA3C&_nc_sid=d885a2",
                "username": "dnyaneshwardongare529"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 0
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "17978023691252499",
            "text": "@hikeinlandempire",
            "created_at": 1692671427,
            "did_report_as_spam": false,
            "owner": {
                "id": "61350563839",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fbth9-1.fna.fbcdn.net/v/t51.2885-19/44884218_345707102882519_2446069589734326272_n.jpg?stp=dst-jpg_e0_s150x150_tt6&_nc_ht=instagram.fbth9-1.fna.fbcdn.net&_nc_cat=1&_nc_oc=Q6cZ2AHf4pnfqUfxDwMvptgXo8Mz7-AmmLmTXmFKJGwMLrsG5gwAKgXo7xggf5xoJJhaUZ0&_nc_ohc=enlbsKnUEpgQ7kNvgGgIxEb&_nc_gid=e40668c38e87445e9a2fda30c6aace8c&edm=AP7HCqgBAAAA&ccb=7-5&ig_cache_key=YW5vbnltb3VzX3Byb2ZpbGVfcGlj.3-ccb7-5&oh=00_AYA7NPEeNhQsRt8VkEU-gGC8tup5y1_x9lG4PypLPrfkCA&oe=6771C9CF&_nc_sid=b09b61",
                "username": "se.rcan2262"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 1
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "17972184221291301",
            "text": "𝐉𝐢𝐬𝐤𝐨 𝐛𝐡𝐢 𝐅𝐨𝐥𝐥𝐨𝐰𝐞𝐫𝐬 𝐥𝐢𝐤𝐞𝐬 𝐕𝐢𝐞𝐰𝐬 𝐜𝐡𝐚𝐡𝐢𝐲𝐞 𝐭𝐨 𝐒𝐌𝐆 𝐤𝐚𝐫𝐨.... 𝐂𝐚𝐥𝐥 𝐦𝐞 ☎️ 𝟖𝟓𝟐𝟏𝟖𝟗𝟐𝟓𝟔𝟐",
            "created_at": 1677393974,
            "did_report_as_spam": false,
            "owner": {
                "id": "12274600046",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/464681142_1052526733018050_7671547865000414193_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=106&_nc_ohc=mL-RqqYDSGEQ7kNvgH3cfFN&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYDkud3oO3UCHHIXysNwuChD4M39zwt8TrB82X0PfkU6Qw&oe=6771C885&_nc_sid=d885a2",
                "username": "makbul.ahmad786"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 1
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "17961439748206466",
            "text": "💸💸",
            "created_at": 1674141404,
            "did_report_as_spam": false,
            "owner": {
                "id": "45262215832",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/141152624_409444990166450_1222245245964228962_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=102&_nc_ohc=YdBJ1Ej9I0MQ7kNvgGkz6Cq&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYC-Z8xQ8zaZ05dFBwlVDPf1Bm7nV-J7F-nWdkcURM-w0w&oe=6771E6DE&_nc_sid=d885a2",
                "username": "godof_lf"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 1
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "17943328754517155",
            "text": "Illinois",
            "created_at": 1669242047,
            "did_report_as_spam": false,
            "owner": {
                "id": "53257073359",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/329009013_514184620914620_2143697034704072316_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=108&_nc_ohc=BDzbDGozAG4Q7kNvgE-fdGG&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYBIZtB2AfcykMtMHVb6pGEOSq9d5YaVNdQxz-V-SIvKOw&oe=6771C668&_nc_sid=d885a2",
                "username": "gina.fiscus"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 0
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "17954858872982629",
            "text": "😍❤️",
            "created_at": 1664748527,
            "did_report_as_spam": false,
            "owner": {
                "id": "49752602762",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/460538769_1961578477641893_3762268212240578579_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=105&_nc_ohc=eqlqN0_csHEQ7kNvgG5vc45&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYCmqH7Iy8eKzcPJCZ8ch_nYtVCtnBR4xbnP3CzCBGvl6A&oe=6771EAFD&_nc_sid=d885a2",
                "username": "exploring_photo_"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 2
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "18175071028217776",
            "text": "Ee",
            "created_at": 1662241701,
            "did_report_as_spam": false,
            "owner": {
                "id": "4338917020",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/387268980_340696465082018_8223437963672147938_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=102&_nc_ohc=0TIoQCBsy5AQ7kNvgFkqg3d&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYA32l0Kd0-NyJCy9RCWLx9kg8dFJOqW8i2B7lEO2FJiNg&oe=6771F6A7&_nc_sid=d885a2",
                "username": "only_me_2408"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 0
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        },
        {
            "id": "17938533677363523",
            "text": "E",
            "created_at": 1662241701,
            "did_report_as_spam": false,
            "owner": {
                "id": "4338917020",
                "is_verified": false,
                "profile_pic_url": "https://instagram.fblr23-1.fna.fbcdn.net/v/t51.2885-19/387268980_340696465082018_8223437963672147938_n.jpg?stp=dst-jpg_s150x150_tt6&_nc_ht=instagram.fblr23-1.fna.fbcdn.net&_nc_cat=102&_nc_ohc=0TIoQCBsy5AQ7kNvgFkqg3d&_nc_gid=687f32643eb04bb59fab2bcc3d241cf8&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AYA32l0Kd0-NyJCy9RCWLx9kg8dFJOqW8i2B7lEO2FJiNg&oe=6771F6A7&_nc_sid=d885a2",
                "username": "only_me_2408"
            },
            "viewer_has_liked": false,
            "edge_liked_by": {
                "count": 0
            },
            "is_restricted_pending": false,
            "edge_threaded_comments": {
                "count": 0,
                "page_info": {
                    "has_next_page": false,
                    "end_cursor": null
                },
                "edges": []
            }
        }
    ]
}
```

## 🔗 Integrations

Instagram Post Details Scraper works with common tools on Apify and beyond:

| Integration | Description |
| --- | --- |
| **Google Sheets** | Export or sync scraped data into spreadsheets |
| **Zapier** | Connect runs to thousands of other apps |
| **Make (Integromat)** | Build multi-step automations around your runs |
| **Slack** | Get notified when a run finishes or fails |
| **Webhooks** | Call your own URL when a run completes |
| **REST API** | Start runs and fetch datasets from code in any language |

Browse more options on [Apify Integrations](https://apify.com/integrations). For programmatic use, see the [Apify API](https://docs.apify.com/api/v2) and the **API** tab on your Actor in the Apify Console.

## 🔗 Related Instagram Scrapers

| Scraper | Description |
| --- | --- |
| [Instagram Followers Count Scraper](https://apify.com/powerful_bachelor/Instagram-Followers-Count-Scraper) | Extract profile info, followers count |
| [Instagram Post Scraper](https://apify.com/powerful_bachelor/Instagram-Posts-Scraper) | Scrape posts from any profile |
| [Instagram Tagged Posts Scraper](https://apify.com/powerful_bachelor/Instagram-Tagged-Mentions-Posts-Scraper) | Scrape tagged & mentioned posts |
| [Instagram Profile Scraper Pro](https://apify.com/powerful_bachelor/instagram-profile-scraper-pro) | Scrape profile engagement metrics |
| [Instagram Reel Scraper](https://apify.com/powerful_bachelor/Instagram-Profile-Reels-Scraper) | Scrapes Instagram Reels data |

## 💬 Feedback & Support

Found a bug or have a feature request? Please create an issue on the Actor's Issues tab in Apify Console. We're always working to improve this scraper!

## 🚀 Unlock Valuable Insights

Instagram Post Details Scraper is an essential tool for extracting and analyzing data from individual Instagram posts. Whether you're looking to gain insights for market research, conduct sentiment analysis, track influencer performance, or build datasets for AI models, this scraper offers a comprehensive and efficient solution.

## Happy scraping! 🎉