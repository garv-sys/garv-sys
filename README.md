![Garv Tandon · Applied ML and software engineering · Jaipur](./route.svg)

I’m a computer science student specialising in **AI and machine learning at Manipal University Jaipur**, graduating in 2028. I work with Python for ML and TypeScript for web apps. I’m also the kind of person who sees a full train and starts looking for a station where I could change trains.

[LinkedIn](https://www.linkedin.com/in/garv-tandon-6b8667295/) · [LeetCode](https://leetcode.com/u/GARV23XYZ/) · [Featured project](https://github.com/garv-sys/railroute-project)

## RailRoute · What if the direct train is full?

I built [RailRoute](https://github.com/garv-sys/railroute-project) to find connections that a direct train search misses. The trickiest part was keeping two questions separate. **Can these trains connect?** And **can I actually get a seat on both?**

| Inside the project | How it works |
| --- | --- |
| [Find a change of trains](https://github.com/garv-sys/railroute-project/blob/main/src/app/api/search-split-candidates/route.ts) | Look for intermediate stations that connect both ends of the journey. |
| [Check the options](https://github.com/garv-sys/railroute-project/blob/main/src/app/api/search-split-enrich/route.ts) | Process up to 30 candidate journeys per request for fare and availability checks. |
| [Show where the data came from](https://github.com/garv-sys/railroute-project/blob/main/src/lib/confidence.ts) | Distinguish live results from cached, fallback, mock and unavailable data. |

*Live railway lookups are offline. The links above go straight to the TypeScript implementation.*

## What I’m exploring in ML

I’ve used **pandas, NumPy and scikit-learn** to prepare data, build features and evaluate classification and regression models. I’m especially interested in error analysis. If two models get the same accuracy, do they make the same mistakes?

## Summer 2027

I’m looking for a **paid eight-week AI/ML internship** between 5 May and 15 July. I’m open to on-site or hybrid work in India and remote work from India. I’d love to help a team evaluate models, investigate data quality issues or build a product around a model.

[Get in touch on LinkedIn ↗](https://www.linkedin.com/in/garv-tandon-6b8667295/)
