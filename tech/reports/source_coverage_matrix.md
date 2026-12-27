# Tech Source Coverage Matrix

- generated_at_utc: 2026-12-27T07:21:22.263916+00:00
- active_url_sources: 63
- active_watchlist_entities: 26
- active_api_sources: 27
- active_rss_sources: 63
- active_sitemap_sources: 0
- metadata_only_sources: 46
- watchlist_checked: 26
- watchlist_hit_count: 93
- candidates_by_method: {'github_api': 42, 'hf_api': 27, 'changelog_snapshot': 5, 'api': 8, 'metadata': 3, 'html': 256, 'rss': 33, 'gdelt': 18, 'arxiv_api': 9}
- content_quality_mix: {'metadata_only': 62, 'summary_only': 83, 'full_text': 256}
- real_candidate_count: 401
- manual_signal_count: 0
- manual_signal_share: 0.0
- real_api_candidate_count: 86
- official_org_candidate_count: 65
- weak_metadata_match_count: 14
- needs_manual_source_strategy_count: 0
- P0 configured/checked/success/failed/zero_hit: 31/31/31/0/0
- missing_critical_entities: []
- verified_timestamp_ratio: 1.0
- full_text/summary/metadata ratio: {'full_text': 0.0, 'summary_only': 0.5118, 'metadata_only': 0.4882}
- primary/independent/community source counts: 27/63/19

| lane | configured_url_sources | P0 configured/checked/success/failed/zero_hit | watchlist_entities | api_sources | rss_sources | sitemap_sources | candidates collected | content quality / method | blockers | priority fix |
|---|---:|---|---:|---:|---:|---:|---:|---|---|---|
| official_ai_labs | 7 | 11/11/11/0/0 | 26 | 0 | 7 | 0 | 102 | method:api=5, method:changelog_snapshot=4, method:github_api=36, method:hf_api=27, method:metadata=3, method:rss=27, quality:metadata_only=59, quality:summary_only=43 | watchlist entities are not URL crawl sources | add RSS/API/direct metadata strategy |
| independent_ai_news | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 296 | method:api=3, method:arxiv_api=9, method:changelog_snapshot=1, method:gdelt=18, method:github_api=6, method:html=256, method:rss=3, quality:full_text=256, quality:metadata_only=3, quality:summary_only=37 | - | monitor |
| china_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 44 | method:api=3, method:arxiv_api=1, method:gdelt=1, method:github_api=24, method:hf_api=15, quality:metadata_only=33, quality:summary_only=11 | - | monitor |
| model_hubs | 0 | 1/1/1/0/0 | 26 | 2 | 0 | 0 | 35 | method:api=8, method:hf_api=27, quality:metadata_only=35 | - | monitor |
| github_releases | 0 | 8/8/8/0/0 | 26 | 13 | 0 | 0 | 42 | method:github_api=42, quality:metadata_only=18, quality:summary_only=24 | - | monitor |
| image_video_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 111 | method:api=5, method:arxiv_api=3, method:changelog_snapshot=5, method:gdelt=2, method:hf_api=9, method:html=72, method:metadata=3, method:rss=12, quality:full_text=72, quality:metadata_only=18, quality:summary_only=21 | - | monitor |
| automation_agents | 0 | 4/4/4/0/0 | 26 | 4 | 0 | 0 | 62 | method:arxiv_api=2, method:gdelt=12, method:github_api=15, method:hf_api=3, method:html=25, method:rss=5, quality:full_text=25, quality:metadata_only=6, quality:summary_only=31 | - | monitor |
| chips_infra | 1 | 4/4/4/0/0 | 0 | 0 | 1 | 0 | 17 | method:arxiv_api=1, method:gdelt=1, method:html=11, method:rss=4, quality:full_text=11, quality:metadata_only=3, quality:summary_only=3 | - | monitor |
| business_funding | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 4 | method:html=3, method:rss=1, quality:full_text=3, quality:summary_only=1 | - | monitor |
| policy_risk | 2 | 3/3/3/0/0 | 0 | 0 | 2 | 0 | 0 | - | - | monitor |
| research_papers | 0 | 0/0/0/0/0 | 0 | 8 | 0 | 0 | 11 | method:arxiv_api=9, method:html=1, method:rss=1, quality:full_text=1, quality:summary_only=10 | - | monitor |
| community_forums | 1 | 0/0/0/0/0 | 0 | 0 | 1 | 0 | 3 | method:rss=3, quality:summary_only=3 | - | monitor |
| gdelt | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 16 | method:gdelt=16, quality:summary_only=16 | - | monitor |
