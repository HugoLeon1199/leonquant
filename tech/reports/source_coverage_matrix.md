# Tech Source Coverage Matrix

- generated_at_utc: 2026-12-04T21:32:34.599296+00:00
- active_url_sources: 63
- active_watchlist_entities: 26
- active_api_sources: 27
- active_rss_sources: 63
- active_sitemap_sources: 0
- metadata_only_sources: 46
- watchlist_checked: 26
- watchlist_hit_count: 104
- candidates_by_method: {'github_api': 42, 'hf_api': 27, 'api': 8, 'changelog_snapshot': 5, 'metadata': 3, 'rss': 32, 'html': 484, 'arxiv_api': 8, 'gdelt': 47}
- content_quality_mix: {'metadata_only': 61, 'summary_only': 111, 'full_text': 484}
- real_candidate_count: 656
- manual_signal_count: 0
- manual_signal_share: 0.0
- real_api_candidate_count: 85
- official_org_candidate_count: 66
- weak_metadata_match_count: 12
- needs_manual_source_strategy_count: 0
- P0 configured/checked/success/failed/zero_hit: 31/31/31/0/0
- missing_critical_entities: []
- verified_timestamp_ratio: 1.0
- full_text/summary/metadata ratio: {'full_text': 0.0, 'summary_only': 0.5159, 'metadata_only': 0.4841}
- primary/independent/community source counts: 27/63/19

| lane | configured_url_sources | P0 configured/checked/success/failed/zero_hit | watchlist_entities | api_sources | rss_sources | sitemap_sources | candidates collected | content quality / method | blockers | priority fix |
|---|---:|---|---:|---:|---:|---:|---:|---|---|---|
| official_ai_labs | 7 | 11/11/11/0/0 | 26 | 0 | 7 | 0 | 100 | method:api=5, method:changelog_snapshot=4, method:github_api=34, method:hf_api=27, method:html=1, method:metadata=3, method:rss=26, quality:full_text=1, quality:metadata_only=58, quality:summary_only=41 | watchlist entities are not URL crawl sources | add RSS/API/direct metadata strategy |
| independent_ai_news | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 553 | method:api=3, method:arxiv_api=8, method:changelog_snapshot=1, method:gdelt=47, method:github_api=8, method:html=483, method:rss=3, quality:full_text=483, quality:metadata_only=3, quality:summary_only=67 | - | monitor |
| china_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 47 | method:api=3, method:github_api=25, method:hf_api=15, method:html=4, quality:full_text=4, quality:metadata_only=33, quality:summary_only=10 | - | monitor |
| model_hubs | 0 | 1/1/1/0/0 | 26 | 2 | 0 | 0 | 36 | method:api=8, method:hf_api=27, method:html=1, quality:full_text=1, quality:metadata_only=35 | - | monitor |
| github_releases | 0 | 8/8/8/0/0 | 26 | 13 | 0 | 0 | 42 | method:github_api=42, quality:metadata_only=18, quality:summary_only=24 | - | monitor |
| image_video_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 180 | method:api=5, method:arxiv_api=2, method:changelog_snapshot=5, method:gdelt=6, method:hf_api=9, method:html=131, method:metadata=3, method:rss=19, quality:full_text=131, quality:metadata_only=19, quality:summary_only=30 | - | monitor |
| automation_agents | 0 | 4/4/4/0/0 | 26 | 4 | 0 | 0 | 80 | method:arxiv_api=2, method:gdelt=14, method:github_api=12, method:hf_api=3, method:html=47, method:rss=2, quality:full_text=47, quality:metadata_only=6, quality:summary_only=27 | - | monitor |
| chips_infra | 1 | 4/4/4/0/0 | 0 | 0 | 1 | 0 | 28 | method:gdelt=6, method:html=19, method:rss=3, quality:full_text=19, quality:metadata_only=2, quality:summary_only=7 | - | monitor |
| business_funding | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 9 | method:html=9, quality:full_text=9 | - | monitor |
| policy_risk | 2 | 3/3/3/0/0 | 0 | 0 | 2 | 0 | 0 | - | - | monitor |
| research_papers | 0 | 0/0/0/0/0 | 0 | 8 | 0 | 0 | 11 | method:arxiv_api=8, method:gdelt=1, method:html=2, quality:full_text=2, quality:summary_only=9 | - | monitor |
| community_forums | 1 | 0/0/0/0/0 | 0 | 0 | 1 | 0 | 3 | method:rss=3, quality:summary_only=3 | - | monitor |
| gdelt | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 47 | method:gdelt=47, quality:summary_only=47 | - | monitor |
