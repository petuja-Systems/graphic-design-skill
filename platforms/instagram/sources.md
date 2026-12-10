# Instagram platform sources and evidence

Reviewed 2026-12-10. Platform behavior can change with app versions, accounts, regions, publishing routes and UI changes. Record the source date/verification scope rather than infer a universal behavior from a single client. The design profile is a dated snapshot, not an integration test.

## Platform documentation

| ID | Source | Evidence consulted | Application and limit |
| --- | --- | --- | --- |
| IG01 | Instagram Help Center, *Image resolution of photos you share on Instagram*. [Canonical article](https://help.instagram.com/1631821640426723) · [Accessible official help copy](https://my.workplace.com/help/instagram/1631821640426723) | Canonical URL required login; official help copy opened successfully | Native photo width and supported aspect-ratio range (320–1080 px; 3:4 through 1.91:1); unsupported ratios can be cropped. Does not specify grid thumbnail geometry or API limits. |
| IG02 | Instagram developer reference, *IG User Media*. [Image and story specifications](https://developers.facebook.com/documentation/instagram-platform/instagram-graph-api/reference/ig-user/media) | Relevant image and story specifications and alt-text update, opened | API feed JPEG, 8 MB, 4:5–1.91:1, 320–1440 px width scaling, sRGB; separate story JPEG, 8 MB, sRGB, 9:16 recommendation. API descriptions are not native-app requirements and can change. |
| IG03 | Instagram for Business course, *How to use Instagram Stories to market your business*. [Official course](https://business-auth.facebook.com/business/learn/lessons/instagram-stories) | Full relevant FAQ and presentation guidance, opened | Recommends 1080 × 1920 / 9:16, warns about UI overlap and acknowledges UI evolution. Does not specify a universal organic safe rectangle. |
| IG04 | Instagram developer guide, *Content Publishing*. [Official guide](https://developers.facebook.com/documentation/instagram-platform/content-publishing) | Carousel section and alt-text update, opened | Documents up to 20 carousel items and first-image crop behavior for API publishing. Alt text for image posts is documented; stories and reels excluded from that field. Does not guarantee any scheduler's limits. |
| IG05 | Meta Ads Guide, *Awareness image ad specifications on Instagram Stories*. [Official placement guide](https://business-auth.facebook.com/business/ads-guide/update/image/instagram-story) | Current placement guidance, accessible | Paid image-ad overlay buffer approximations: top 14%, bottom 35%, sides 6%. Paid placement is outside project scope; these figures are not organic story requirements. |

## Documented platform changes and secondary observations

| ID | Source | Evidence consulted | Application and limit |
| --- | --- | --- | --- |
| IG06 | Gray, J. (2025-05-29). *Instagram Finally Adds Support for 3:4 Aspect Ratio Photos*. [PetaPixel](https://petapixel.com/2025/05/29/instagram-finally-adds-support-for-34-aspect-ratio-photos/) | Reports platform announcement; the original public announcement could not be opened during review | Native 3:4 support for single photos and carousels. Current still-image range is independently supported by IG01; does not establish API support. |
| IG07 | Hutchinson, A. (2025-01-19). *Instagram Updates Profile Grid With Vertical-Aligned Thumbnails*. [Social Media Today](https://www.socialmediatoday.com/news/instagram-rolls-out-vertically-aligned-profile-grid/737777/) | Reporting on profile UI rollout | Profile previews shifted toward portrait tiles; not a precise official geometry guarantee. |
| IG08 | Hutchinson, A. (2026-03-01). *Instagram introduces thumbnail post editing for grids*. [Social Media Today](https://www.socialmediatoday.com/news/instagram-introduces-thumbnail-post-editing-for-grids/813444/) | Reporting on thumbnail customization | Preview presentation can be adjusted; use destination preview if available, not rigid assumptions. |
| IG09 | Mellow Hub (2026). *Instagram grid maker: sizes and posting order*. [Observed grid dimensions](https://www.mellow.world/hub/answers/how-to-make-an-instagram-grid) | Third-party desktop observation dated 2026-10-11, not independently reproduced | Supports using a centered 3:4 portrait crop for a reproducible project preview model. No guarantee for other clients or account-specific settings. |

## Mobile viewing research

| ID | Source | Evidence consulted | Relevant insight and limits |
| --- | --- | --- | --- |
| MR01 | Atilgan, N., Xiong, Y.-Z. & Legge, G. E. (2020). Reconciling print-size and display-size constraints on reading. *PNAS*, 117(48), 30276–30284. [DOI](https://doi.org/10.1073/pnas.2007514117) | Abstract, significance and selected full-text sections | Continuous-text reading performance is constrained jointly by character size and display size. Small screens and low vision can narrow the range of comfortable text sizes; not a measured minimum font size for Instagram. |
| MR02 | Yeh, P.-C. (2015). A study on visual limitation of age, numerical size, and exposure time while users operate mobile devices. *Perceptual and Motor Skills*, 121(3), 823–831. [DOI](https://doi.org/10.2466/24.PMS.121c26x3) · [Abstract](https://pubmed.ncbi.nlm.nih.gov/26654989/) | Abstract | Reading accuracy differed by age, displayed text size and exposure conditions in a mobile task. Supports more generous readable content for demanding audiences; results not transferable as exact poster sizes or viewing durations. |
| MR03 | Mayer, A. T., Ohme, J., Maslowska, E. & Segijn, C. M. (2024). Headlines, pictures, likes: Attention to social media newsfeed post elements on smartphones and in public. *Social Media + Society*, 10(2). [DOI](https://doi.org/10.1177/20563051241245666) · [University-hosted paper](https://refubium.fu-berlin.de/bitstream/handle/fub188/43335/Headlines_Pictures_Likes.pdf?isAllowed=y&sequence=1) | Abstract, results discussion and limitations | Device and usage context influenced the allocation of visual attention to different components in a simulated Facebook newsfeed experiment with university students. No universal eye path, scrolling deadline or engagement formula. |
| MR04 | Gaul, A., Pohl, K., Schmidbauer, E., Kümpel, A. S. & Haßler, J. (2025). Visual attention to mobilizing political social media posts: An eye-tracking study. *Journal of Visual Political Communication*, 12(1), 55–80. [DOI](https://doi.org/10.1386/jvpc_00047_1) · [University record](https://epub.ub.uni-muenchen.de/132457/) | Abstract | Attention and outcomes depended on task/context in the tested Instagram posts. Used only as a boundary on claims about attention, not as political targeting guidance, a general design formula or evidence for attendance. |

Also apply the platform-independent [M2 source register](../../knowledge/sources.md), especially R01 and R13 on character size and older readers, S01–S03 on accessibility, and P03 on clear communication. The project translates these into conservative visual checks; none of these papers establishes a universal Instagram poster layout.

## Source maintenance

- Prefer current official native-app guidance and the relevant official delivery-route reference. Check original text and note access limits; use reliable corroboration if a primary source is unavailable.
- When sources disagree, distinguish whether they describe native app, profile thumbnail, API, scheduler or paid placement; do not merge different rules.
- Keep changing technical assumptions in `formats.yaml` and update related profiles, examples and verification cases together.
- Explicitly label project heuristics. The organic safe-zone numbers, preview widths, centered crop model and feed margin are not platform-mandated or empirically validated thresholds.
- Recheck material platform claims before a public release or when a requested route behaves unexpectedly. Actual live UI testing requires an authorized environment and is not accomplished by reading documentation.
