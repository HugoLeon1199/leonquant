# Tech Source Coverage Matrix

- generated_at_utc: 2026-12-23T23:51:55.858903+00:00
- active_url_sources: 63
- active_watchlist_entities: 26
- active_api_sources: 27
- active_rss_sources: 63
- active_sitemap_sources: 0
- metadata_only_sources: 46
- watchlist_checked: 26
- watchlist_hit_count: 118
- candidates_by_method: {'github_api': 42, 'hf_api': 27, 'changelog_snapshot': 5, 'api': 8, 'metadata': 3, 'arxiv_api': 10, 'html': 507, 'rss': 31, 'gdelt': 47}
- content_quality_mix: {'summary_only': 111, 'metadata_only': 62, 'full_text': 507}
- real_candidate_count: 680
- manual_signal_count: 0
- manual_signal_share: 0.0
- real_api_candidate_count: 87
- official_org_candidate_count: 65
- weak_metadata_match_count: 14
- needs_manual_source_strategy_count: 0
- P0 configured/checked/success/failed/zero_hit: 31/31/31/0/0
- missing_critical_entities: []
- verified_timestamp_ratio: 1.0
- full_text/summary/metadata ratio: {'full_text': 0.0, 'summary_only': 0.5156, 'metadata_only': 0.4844}
- primary/independent/community source counts: 27/63/19

| lane | configured_url_sources | P0 configured/checked/success/failed/zero_hit | watchlist_entities | api_sources | rss_sources | sitemap_sources | candidates collected | content quality / method | blockers | priority fix |
|---|---:|---|---:|---:|---:|---:|---:|---|---|---|
| official_ai_labs | 7 | 11/11/11/0/0 | 26 | 0 | 7 | 0 | 100 | method:api=6, method:changelog_snapshot=4, method:github_api=33, method:hf_api=27, method:html=2, method:metadata=3, method:rss=25, quality:full_text=2, quality:metadata_only=60, quality:summary_only=38 | watchlist entities are not URL crawl sources | add RSS/API/direct metadata strategy |
| independent_ai_news | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 577 | method:api=2, method:arxiv_api=10, method:changelog_snapshot=1, method:gdelt=47, method:github_api=9, method:html=505, method:rss=3, quality:full_text=505, quality:metadata_only=2, quality:summary_only=70 | - | monitor |
| china_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 47 | method:api=2, method:gdelt=2, method:github_api=24, method:hf_api=16, method:html=2, method:rss=1, quality:full_text=2, quality:metadata_only=33, quality:summary_only=12 | - | monitor |
| model_hubs | 0 | 1/1/1/0/0 | 26 | 2 | 0 | 0 | 35 | method:api=8, method:hf_api=27, quality:metadata_only=35 | - | monitor |
| github_releases | 0 | 8/8/8/0/0 | 26 | 13 | 0 | 0 | 42 | method:github_api=42, quality:metadata_only=18, quality:summary_only=24 | - | monitor |
| image_video_ai | 0 | 0/0/0/0/0 | 26 | 0 | 0 | 0 | 186 | method:api=6, method:arxiv_api=2, method:changelog_snapshot=5, method:gdelt=6, method:hf_api=8, method:html=144, method:metadata=3, method:rss=12, quality:full_text=144, quality:metadata_only=18, quality:summary_only=24 | - | monitor |
| automation_agents | 0 | 4/4/4/0/0 | 26 | 4 | 0 | 0 | 126 | method:arxiv_api=6, method:gdelt=26, method:github_api=13, method:hf_api=3, method:html=75, method:rss=3, quality:full_text=75, quality:metadata_only=6, quality:summary_only=45 | - | monitor |
| chips_infra | 1 | 4/4/4/0/0 | 0 | 0 | 1 | 0 | 21 | method:gdelt=9, method:html=7, method:rss=5, quality:full_text=7, quality:metadata_only=3, quality:summary_only=11 | - | monitor |
| business_funding | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 9 | method:html=9, quality:full_text=9 | - | monitor |
| policy_risk | 2 | 3/3/3/0/0 | 0 | 0 | 2 | 0 | 0 | - | - | monitor |
| research_papers | 0 | 0/0/0/0/0 | 0 | 8 | 0 | 0 | 9 | method:arxiv_api=8, method:html=1, quality:full_text=1, quality:summary_only=8 | - | monitor |
| community_forums | 1 | 0/0/0/0/0 | 0 | 0 | 1 | 0 | 3 | method:rss=3, quality:summary_only=3 | - | monitor |
| gdelt | 0 | 0/0/0/0/0 | 0 | 0 | 0 | 0 | 41 | method:gdelt=41, quality:summary_only=41 | - | monitor |
