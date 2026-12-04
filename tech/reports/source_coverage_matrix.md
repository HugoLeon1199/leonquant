# Tech Source Coverage Matrix

- generated_at_utc: 2026-12-04T08:20:27.764937+00:00
- active_url_sources: 63
- active_watchlist_entities: 26
- active_api_sources: 27
- active_rss_sources: 63
- active_sitemap_sources: 0
- metadata_only_sources: 46
- watchlist_checked: 26
- watchlist_hit_count: 114
- candidates_by_method: {'github_api': 42, 'hf_api': 27, 'api': 8, 'changelog_snapshot': 5, 'metadata': 3, 'html': 722, 'rss': 33, 'arxiv_api': 8, 'gdelt': 59}
- content_quality_mix: {'metadata_only': 61, 'summary_only': 124, 'full_text': 722}
- real_candidate_count: 907
- manual_signal_count: 0
- manual_signal_share: 0.0
- real_api_candidate_count: 85
- official_org_candidate_count: 66
- weak_metadata_match_count: 11
- needs_manual_source_strategy_count: 0
- P0 configured/checked/success/failed/zero_hit: 31/31/31/0/0
- missing_critical_entities: []
- verified_timestamp_ratio: 1.0
- full_text/summary/metadata ratio: {'full_text': 0.0, 'summary_only': 0.5159, 'metadata_only': 0.4841}
- primary/independent/community source counts: 27/63/19

| lane | configured_url_sources | P0 configured/checked/success/failed/zero_hit | watchlist_entities | api_sources | rss_sources | sitemap_sources | candidates collected | content quality / method | blockers | priority fix |
|---|---:|---|---:|---:|---:|---:|---:|---|---|---|
| official_ai_labs | 7 | 11/11/11/0/0 | 26 | 0 | 7 | 0 | 105 | method:api=6, method:changelog_snapshot=4, method:github_api=33, method:hf_api=27, method:html=5, method:metadata=3, method:rss=27, quality:full_text=5, quality:metadata_only=59, quality:summary_only=41 | watchlist entities are not URL crawl sources | add RSS/API/direct metadata strategy |
| independent_ai_news | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 799 | method:api=2, method:arxiv_api=8, method:changelog_snapshot=1, method:gdelt=59, method:github_api=9, method:html=717, method:rss=3, quality:full_text=717, quality:metadata_only=2, quality:summary_only=80 | - | monitor |
| china_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 47 | method:api=2, method:github_api=24, method:hf_api=15, method:html=6, quality:full_text=6, quality:metadata_only=32, quality:summary_only=9 | - | monitor |
| model_hubs | 0 | 1/1/1/0/0 | 26 | 2 | 0 | 0 | 38 | method:api=8, method:hf_api=27, method:html=3, quality:full_text=3, quality:metadata_only=35 | - | monitor |
| github_releases | 0 | 8/8/8/0/0 | 26 | 13 | 0 | 0 | 42 | method:github_api=42, quality:metadata_only=18, quality:summary_only=24 | - | monitor |
| image_video_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 214 | method:api=6, method:arxiv_api=2, method:changelog_snapshot=5, method:gdelt=6, method:hf_api=9, method:html=164, method:metadata=3, method:rss=19, quality:full_text=164, quality:metadata_only=20, quality:summary_only=30 | - | monitor |
| automation_agents | 0 | 4/4/4/0/0 | 26 | 4 | 0 | 0 | 124 | method:arxiv_api=2, method:gdelt=12, method:github_api=12, method:hf_api=3, method:html=92, method:rss=3, quality:full_text=92, quality:metadata_only=6, quality:summary_only=26 | - | monitor |
| chips_infra | 1 | 4/4/4/0/0 | 0 | 0 | 1 | 0 | 36 | method:gdelt=9, method:html=23, method:rss=4, quality:full_text=23, quality:metadata_only=2, quality:summary_only=11 | - | monitor |
| business_funding | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 12 | method:html=12, quality:full_text=12 | - | monitor |
| policy_risk | 2 | 3/3/3/0/0 | 0 | 0 | 2 | 0 | 0 | - | - | monitor |
| research_papers | 0 | 0/0/0/0/0 | 0 | 8 | 0 | 0 | 11 | method:arxiv_api=8, method:gdelt=1, method:html=2, quality:full_text=2, quality:summary_only=9 | - | monitor |
| community_forums | 1 | 0/0/0/0/0 | 0 | 0 | 1 | 0 | 3 | method:rss=3, quality:summary_only=3 | - | monitor |
| gdelt | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 57 | method:gdelt=57, quality:summary_only=57 | - | monitor |
