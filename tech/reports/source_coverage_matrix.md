# Tech Source Coverage Matrix

- generated_at_utc: 2027-01-02T07:53:53.605836+00:00
- active_url_sources: 63
- active_watchlist_entities: 26
- active_api_sources: 27
- active_rss_sources: 63
- active_sitemap_sources: 0
- metadata_only_sources: 46
- watchlist_checked: 26
- watchlist_hit_count: 89
- candidates_by_method: {'github_api': 42, 'hf_api': 27, 'api': 8, 'changelog_snapshot': 5, 'metadata': 3, 'html': 250, 'rss': 33, 'arxiv_api': 7, 'gdelt': 11}
- content_quality_mix: {'metadata_only': 62, 'summary_only': 74, 'full_text': 250}
- real_candidate_count: 386
- manual_signal_count: 0
- manual_signal_share: 0.0
- real_api_candidate_count: 84
- official_org_candidate_count: 67
- weak_metadata_match_count: 16
- needs_manual_source_strategy_count: 0
- P0 configured/checked/success/failed/zero_hit: 31/31/31/0/0
- missing_critical_entities: []
- verified_timestamp_ratio: 1.0
- full_text/summary/metadata ratio: {'full_text': 0.0, 'summary_only': 0.504, 'metadata_only': 0.496}
- primary/independent/community source counts: 27/63/19

| lane | configured_url_sources | P0 configured/checked/success/failed/zero_hit | watchlist_entities | api_sources | rss_sources | sitemap_sources | candidates collected | content quality / method | blockers | priority fix |
|---|---:|---|---:|---:|---:|---:|---:|---|---|---|
| official_ai_labs | 7 | 11/11/11/0/0 | 26 | 0 | 7 | 0 | 101 | method:api=5, method:changelog_snapshot=4, method:github_api=35, method:hf_api=27, method:metadata=3, method:rss=27, quality:metadata_only=59, quality:summary_only=42 | watchlist entities are not URL crawl sources | add RSS/API/direct metadata strategy |
| independent_ai_news | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 282 | method:api=3, method:arxiv_api=7, method:changelog_snapshot=1, method:gdelt=11, method:github_api=7, method:html=250, method:rss=3, quality:full_text=250, quality:metadata_only=3, quality:summary_only=29 | - | monitor |
| china_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 46 | method:api=3, method:github_api=25, method:hf_api=15, method:html=3, quality:full_text=3, quality:metadata_only=33, quality:summary_only=10 | - | monitor |
| model_hubs | 0 | 1/1/1/0/0 | 26 | 2 | 0 | 0 | 36 | method:api=8, method:hf_api=27, method:rss=1, quality:metadata_only=35, quality:summary_only=1 | - | monitor |
| github_releases | 0 | 8/8/8/0/0 | 26 | 13 | 0 | 0 | 42 | method:github_api=42, quality:metadata_only=18, quality:summary_only=24 | - | monitor |
| image_video_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 99 | method:api=5, method:arxiv_api=2, method:changelog_snapshot=5, method:gdelt=3, method:github_api=1, method:hf_api=9, method:html=54, method:metadata=3, method:rss=17, quality:full_text=54, quality:metadata_only=19, quality:summary_only=26 | - | monitor |
| automation_agents | 0 | 4/4/4/0/0 | 26 | 4 | 0 | 0 | 51 | method:arxiv_api=3, method:gdelt=5, method:github_api=14, method:hf_api=3, method:html=24, method:rss=2, quality:full_text=24, quality:metadata_only=6, quality:summary_only=21 | - | monitor |
| chips_infra | 1 | 4/4/4/0/0 | 0 | 0 | 1 | 0 | 12 | method:html=10, method:rss=2, quality:full_text=10, quality:metadata_only=1, quality:summary_only=1 | - | monitor |
| business_funding | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 1 | method:html=1, quality:full_text=1 | - | monitor |
| policy_risk | 2 | 3/3/3/0/0 | 0 | 0 | 2 | 0 | 0 | - | - | monitor |
| research_papers | 0 | 0/0/0/0/0 | 0 | 8 | 0 | 0 | 8 | method:arxiv_api=7, method:rss=1, quality:summary_only=8 | - | monitor |
| community_forums | 1 | 0/0/0/0/0 | 0 | 0 | 1 | 0 | 3 | method:rss=3, quality:summary_only=3 | - | monitor |
| gdelt | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 11 | method:gdelt=11, quality:summary_only=11 | - | monitor |
