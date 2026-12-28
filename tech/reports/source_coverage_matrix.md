# Tech Source Coverage Matrix

- generated_at_utc: 2026-12-28T08:16:41.434274+00:00
- active_url_sources: 63
- active_watchlist_entities: 26
- active_api_sources: 27
- active_rss_sources: 63
- active_sitemap_sources: 0
- metadata_only_sources: 46
- watchlist_checked: 26
- watchlist_hit_count: 73
- candidates_by_method: {'github_api': 42, 'hf_api': 26, 'changelog_snapshot': 5, 'api': 8, 'metadata': 3, 'rss': 33, 'html': 3, 'arxiv_api': 9}
- content_quality_mix: {'metadata_only': 61, 'summary_only': 65, 'full_text': 3}
- real_candidate_count: 129
- manual_signal_count: 0
- manual_signal_share: 0.0
- real_api_candidate_count: 85
- official_org_candidate_count: 65
- weak_metadata_match_count: 13
- needs_manual_source_strategy_count: 0
- P0 configured/checked/success/failed/zero_hit: 31/31/31/0/0
- missing_critical_entities: []
- verified_timestamp_ratio: 1.0
- full_text/summary/metadata ratio: {'full_text': 0.0, 'summary_only': 0.5159, 'metadata_only': 0.4841}
- primary/independent/community source counts: 27/63/19

| lane | configured_url_sources | P0 configured/checked/success/failed/zero_hit | watchlist_entities | api_sources | rss_sources | sitemap_sources | candidates collected | content quality / method | blockers | priority fix |
|---|---:|---|---:|---:|---:|---:|---:|---|---|---|
| official_ai_labs | 7 | 11/11/11/0/0 | 26 | 0 | 7 | 0 | 101 | method:api=5, method:changelog_snapshot=4, method:github_api=35, method:hf_api=26, method:html=1, method:metadata=3, method:rss=27, quality:full_text=1, quality:metadata_only=58, quality:summary_only=42 | watchlist entities are not URL crawl sources | add RSS/API/direct metadata strategy |
| independent_ai_news | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 25 | method:api=3, method:arxiv_api=9, method:changelog_snapshot=1, method:github_api=7, method:html=2, method:rss=3, quality:full_text=2, quality:metadata_only=3, quality:summary_only=20 | - | monitor |
| china_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 44 | method:api=3, method:arxiv_api=1, method:github_api=23, method:hf_api=16, method:html=1, quality:full_text=1, quality:metadata_only=34, quality:summary_only=9 | - | monitor |
| model_hubs | 0 | 1/1/1/0/0 | 26 | 2 | 0 | 0 | 34 | method:api=8, method:hf_api=26, quality:metadata_only=34 | - | monitor |
| github_releases | 0 | 8/8/8/0/0 | 26 | 13 | 0 | 0 | 43 | method:github_api=42, method:html=1, quality:full_text=1, quality:metadata_only=18, quality:summary_only=24 | - | monitor |
| image_video_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 37 | method:api=5, method:arxiv_api=3, method:changelog_snapshot=5, method:github_api=1, method:hf_api=9, method:metadata=3, method:rss=11, quality:metadata_only=18, quality:summary_only=19 | - | monitor |
| automation_agents | 0 | 4/4/4/0/0 | 26 | 4 | 0 | 0 | 24 | method:arxiv_api=2, method:github_api=14, method:hf_api=1, method:html=2, method:rss=5, quality:full_text=2, quality:metadata_only=4, quality:summary_only=18 | - | monitor |
| chips_infra | 1 | 4/4/4/0/0 | 0 | 0 | 1 | 0 | 4 | method:arxiv_api=1, method:rss=3, quality:metadata_only=2, quality:summary_only=2 | - | monitor |
| business_funding | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 1 | method:rss=1, quality:summary_only=1 | - | monitor |
| policy_risk | 2 | 3/3/3/0/0 | 0 | 0 | 2 | 0 | 0 | - | - | monitor |
| research_papers | 0 | 0/0/0/0/0 | 0 | 8 | 0 | 0 | 9 | method:arxiv_api=9, quality:summary_only=9 | - | monitor |
| community_forums | 1 | 0/0/0/0/0 | 0 | 0 | 1 | 0 | 3 | method:rss=3, quality:summary_only=3 | - | monitor |
| gdelt | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 0 | - | - | monitor |
