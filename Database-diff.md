```
Running "liquibase:diff" (liquibase) task

Diff Results:
Reference Database: toloka@localhost @ jdbc:mysql://localhost:3306/toloka_old?useSSL=false (Default Schema: toloka_old)
Comparison Database: toloka@172.18.0.1 @ jdbc:mysql://127.0.0.1:33061/toloka?useSSL=false (Default Schema: toloka)
Compared Schemas: toloka_old -> toloka
Product Name: EQUAL
Product Version:
     Reference:   '5.5.52-log'
     Target: '5.7.18-15'
Missing Catalog(s): NONE
Unexpected Catalog(s): NONE
Changed Catalog(s): NONE
...
```

## Різниця таблиць

|   | toloka_old | toloka |   |
| - | ---------- | ------ | - |
| - | bb_attachments_rating | |
| | | bb_auth_access_snap | + |
| - | bb_bt_config
| | | bb_bt_dlstatus | + |
| | | bb_bt_dlstatus_snap | + |
| | | bb_bt_last_torstat | + |
| | | bb_bt_last_userstat | + |
| - | bb_bt_search_results
| | | bb_bt_torhelp | + |
| - | bb_bt_torrents_del
| | | bb_bt_torstat | + |
| | | bb_bt_tracker_snap | + |
| | | bb_bt_user_settings | + |
| - | bb_bt_users_dl_status
| - | bb_confirm
| | | bb_cron | + |
| - | bb_dl_st_prevs_list
| - | bb_easymod
| - | bb_easymod_processed_files
| - | bb_flags
| - | bb_forbidden_extensions
| - | bb_forum_prune
| | | bb_log | + |
| | | bb_poll_users | + |
| | | bb_poll_votes | + |
| - | bb_posts_edit
| | | bb_posts_html | + |
| | | bb_posts_search | + |
| | | bb_search_rebuild | + |
| - | bb_search_wordlist
| - | bb_search_wordmatch
| - | bb_sessions_keys
| - | bb_themes
| - | bb_themes_name
| | | bb_topic_tpl | + |
| - | bb_topics_move
| - | bb_vote_desc
| - | bb_vote_results
| - | bb_vote_voters
| - | bb_warnings
| - | bb_warnings_text
| | | buf_last_seeder | + |
| | | buf_topic_view | + |
