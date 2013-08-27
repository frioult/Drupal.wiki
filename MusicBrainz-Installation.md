    $ carton exec ./admin/InitDb.pl -- --postgres=muscibrainz --createdb --import .../musicbrainz/mbdump.tar --echo
    Tue Aug 27 00:58:16 2013 : InitDb.pl starting
    CREATE SCHEMA
    CREATE SCHEMA
    CREATE SCHEMA
    CREATE SCHEMA
    CREATE SCHEMA
    CREATE SCHEMA
    Tue Aug 27 00:58:17 2013 : Installing extensions (Extensions.sql)
    Tue Aug 27 00:58:17 2013 : Creating tables ... (CreateTables.sql)
    Tue Aug 27 00:58:19 2013 : Creating tables ... (caa/CreateTables.sql)
    Tue Aug 27 00:58:19 2013 : Creating documentation tables ... (documentation/CreateTables.sql)
    Tue Aug 27 00:58:20 2013 : Creating tables ... (report/CreateTables.sql)
    Tue Aug 27 00:58:20 2013 : Creating statistics tables ... (statistics/CreateTables.sql)
    Tue Aug 27 00:58:21 2013 : Creating wikidocs tables ... (wikidocs/CreateTables.sql)
    Unknown option: postgres
    Unknown option: createdb
    Unknown option: import
    Unknown option: echo
    Tue Aug 27 00:58:21 2013 : Pre-checking /media/ce33b855-099e-4002-a8b9-c72b2e689fa0/rioultf/these/bases/music/musicbrainz/mbdump.tar
    Tue Aug 27 00:58:21 2013 : tar -C /tmp/MBImport-guDvYHHW  -xvf /media/ce33b855-099e-4002-a8b9-c72b2e689fa0/rioultf/these/bases/music/musicbrainz/mbdump.tar
    TIMESTAMP
    COPYING
    README
    REPLICATION_SEQUENCE
    SCHEMA_SEQUENCE
    mbdump/area
    mbdump/area_type
    mbdump/area_alias
    mbdump/country_area
    mbdump/area_alias_type
    mbdump/area_gid_redirect
    mbdump/iso_3166_1
    mbdump/iso_3166_2
    mbdump/iso_3166_3
    mbdump/artist
    mbdump/artist_alias
    mbdump/artist_alias_type
    mbdump/artist_credit
    mbdump/artist_credit_name
    mbdump/artist_gid_redirect
    mbdump/artist_ipi
    mbdump/artist_isni
    mbdump/artist_name
    mbdump/artist_type
    mbdump/cdtoc
    mbdump/clientversion
    mbdump/gender
    mbdump/isrc
    mbdump/iswc
    mbdump/l_area_area
    mbdump/l_area_artist
    mbdump/l_area_label
    mbdump/l_area_recording
    mbdump/l_area_release
    mbdump/l_area_release_group
    mbdump/l_area_url
    mbdump/l_area_work
    mbdump/l_artist_artist
    mbdump/l_artist_label
    mbdump/l_artist_recording
    mbdump/l_artist_release
    mbdump/l_artist_release_group
    mbdump/l_artist_url
    mbdump/l_artist_work
    mbdump/l_label_label
    mbdump/l_label_recording
    mbdump/l_label_release
    mbdump/l_label_release_group
    mbdump/l_label_url
    mbdump/l_label_work
    mbdump/l_recording_recording
    mbdump/l_recording_release
    mbdump/l_recording_release_group
    mbdump/l_recording_url
    mbdump/l_recording_work
    mbdump/l_release_group_release_group
    mbdump/l_release_group_url
    mbdump/l_release_group_work
    mbdump/l_release_release
    mbdump/l_release_release_group
    mbdump/l_release_url
    mbdump/l_release_work
    mbdump/l_url_url
    mbdump/l_url_work
    mbdump/l_work_work
    mbdump/label
    mbdump/label_alias
    mbdump/label_alias_type
    mbdump/label_gid_redirect
    mbdump/label_ipi
    mbdump/label_isni
    mbdump/label_name
    mbdump/label_type
    mbdump/language
    mbdump/link
    mbdump/link_attribute
    mbdump/link_attribute_credit
    mbdump/link_attribute_type
    mbdump/link_creditable_attribute_type
    mbdump/link_type
    mbdump/link_type_attribute_type
    mbdump/medium
    mbdump/medium_cdtoc
    mbdump/medium_format
    mbdump/puid
    mbdump/recording
    mbdump/recording_gid_redirect
    mbdump/recording_puid
    mbdump/release
    mbdump/release_country
    mbdump/release_gid_redirect
    mbdump/release_group
    mbdump/release_group_gid_redirect
    mbdump/release_group_primary_type
    mbdump/release_group_secondary_type
    mbdump/release_group_secondary_type_join
    mbdump/release_label
    mbdump/release_name
    mbdump/release_packaging
    mbdump/release_status
    mbdump/release_unknown_country
    mbdump/replication_control
    mbdump/script
    mbdump/script_language
    mbdump/track
    mbdump/track_gid_redirect
    mbdump/track_name
    mbdump/url
    mbdump/url_gid_redirect
    mbdump/work
    mbdump/work_alias
    mbdump/work_alias_type
    mbdump/work_attribute
    mbdump/work_attribute_type
    mbdump/work_attribute_type_allowed_value
    mbdump/work_gid_redirect
    mbdump/work_name
    mbdump/work_type
    Tue Aug 27 00:59:39 2013 : Validating snapshot
    Tue Aug 27 00:59:40 2013 : Snapshot timestamp is 2013-08-24 03:30:13.106613+00
    Tue Aug 27 00:59:40 2013 : This snapshot corresponds to replication sequence #70652
    Tue Aug 27 00:59:40 2013 : starting import
    Table                               Rows est%  rows/sec
    No data file found for 'artist_rating_raw', skipping
    No data file found for 'artist_tag_raw', skipping
    No data file found for 'cdtoc_raw', skipping
    No data file found for 'edit', skipping
    No data file found for 'edit_area', skipping
    No data file found for 'edit_artist', skipping
    No data file found for 'edit_label', skipping
    No data file found for 'edit_note', skipping
    No data file found for 'edit_recording', skipping
    No data file found for 'edit_release', skipping
    No data file found for 'edit_release_group', skipping
    No data file found for 'edit_url', skipping
    No data file found for 'edit_work', skipping
    No data file found for 'label_rating_raw', skipping
    No data file found for 'label_tag_raw', skipping
    No data file found for 'recording_rating_raw', skipping
    No data file found for 'recording_tag_raw', skipping
    No data file found for 'release_group_rating_raw', skipping
    No data file found for 'release_group_tag_raw', skipping
    No data file found for 'release_tag_raw', skipping
    No data file found for 'release_raw', skipping
    No data file found for 'track_raw', skipping
    No data file found for 'vote', skipping
    No data file found for 'work_rating_raw', skipping
    No data file found for 'work_tag_raw', skipping
    No data file found for 'annotation', skipping
    No data file found for 'application', skipping
    Tue Aug 27 00:59:41 2013 : load area
    area                               22503 100%     89317 0.25 sec
    Tue Aug 27 00:59:41 2013 : load area_type
    area_type                              4 100%      1212 0.00 sec
    Tue Aug 27 00:59:41 2013 : load area_alias
    area_alias                         11621 100%    115470 0.10 sec
    Tue Aug 27 00:59:42 2013 : load area_alias_type
    area_alias_type                        3 100%       396 0.01 sec
    No data file found for 'area_annotation', skipping
    Tue Aug 27 00:59:42 2013 : load area_gid_redirect
    area_gid_redirect                     49 100%     30378 0.00 sec
    Tue Aug 27 00:59:42 2013 : load country_area
    country_area                         257 100%     43991 0.01 sec
    Tue Aug 27 00:59:42 2013 : load iso_3166_1
    iso_3166_1                           258 100%     45494 0.01 sec
    Tue Aug 27 00:59:42 2013 : load iso_3166_2
    iso_3166_2                          4812 100%    181728 0.03 sec
    Tue Aug 27 00:59:42 2013 : load iso_3166_3
    iso_3166_3                             9 100%      2945 0.00 sec
    Tue Aug 27 00:59:42 2013 : load artist
    artist                            778928 100%     73503 10.60 sec
    Tue Aug 27 00:59:53 2013 : load artist_alias
    artist_alias                      119322 100%     70331 1.70 sec
    Tue Aug 27 00:59:54 2013 : load artist_alias_type
    artist_alias_type                      3 100%        94 0.03 sec
    No data file found for 'artist_annotation', skipping
    Tue Aug 27 00:59:54 2013 : load artist_credit
    artist_credit                     735213 100%     91334 8.05 sec
    Tue Aug 27 01:00:03 2013 : load artist_credit_name
    artist_credit_name               1006852 100%    212843 4.73 sec
    Tue Aug 27 01:00:07 2013 : load artist_gid_redirect
    artist_gid_redirect                25255 100%    194989 0.13 sec
    Tue Aug 27 01:00:07 2013 : load artist_ipi
    artist_ipi                          9497 100%    101416 0.09 sec
    Tue Aug 27 01:00:08 2013 : load artist_isni
    artist_isni                         1992 100%     62277 0.03 sec
    No data file found for 'artist_meta', skipping
    Tue Aug 27 01:00:08 2013 : load artist_name
    artist_name                      1542202 100%    213555 7.22 sec
    No data file found for 'artist_tag', skipping
    Tue Aug 27 01:00:15 2013 : load artist_type
    artist_type                            3 100%       150 0.02 sec
    No data file found for 'autoeditor_election', skipping
    No data file found for 'autoeditor_election_vote', skipping
    Tue Aug 27 01:00:15 2013 : load cdtoc
    cdtoc                             547080 100%     61548 8.89 sec
    Tue Aug 27 01:00:24 2013 : load clientversion
    clientversion                        257 100%     13760 0.02 sec
    No data file found for 'editor', skipping
    No data file found for 'editor_oauth_token', skipping
    No data file found for 'editor_preference', skipping
    No data file found for 'editor_language', skipping
    No data file found for 'editor_sanitised', skipping
    No data file found for 'editor_subscribe_artist', skipping
    No data file found for 'editor_subscribe_collection', skipping
    No data file found for 'editor_subscribe_editor', skipping
    No data file found for 'editor_subscribe_label', skipping
    No data file found for 'editor_watch_artist', skipping
    No data file found for 'editor_watch_preferences', skipping
    No data file found for 'editor_watch_release_group_type', skipping
    No data file found for 'editor_watch_release_status', skipping
    Tue Aug 27 01:00:24 2013 : load gender
    gender                                 3 100%      1516 0.00 sec
    Tue Aug 27 01:00:24 2013 : load isrc
    isrc                              338122 100%    127968 2.64 sec
    Tue Aug 27 01:00:27 2013 : load iswc
    iswc                               50888 100%     38970 1.31 sec
    Tue Aug 27 01:00:28 2013 : load l_area_area
    l_area_area                        22259 100%    248987 0.09 sec
    Tue Aug 27 01:00:28 2013 : load l_area_artist
    Tue Aug 27 01:00:28 2013 : load l_area_label
    Tue Aug 27 01:00:28 2013 : load l_area_recording
    Tue Aug 27 01:00:28 2013 : load l_area_release
    Tue Aug 27 01:00:28 2013 : load l_area_release_group
    Tue Aug 27 01:00:28 2013 : load l_area_url
    l_area_url                         44889 100%    174501 0.26 sec
    Tue Aug 27 01:00:29 2013 : load l_area_work
    l_area_work                          192 100%      6763 0.03 sec
    Tue Aug 27 01:00:29 2013 : load l_artist_artist
    l_artist_artist                   175280 100%    180305 0.97 sec
    Tue Aug 27 01:00:30 2013 : load l_artist_label
    l_artist_label                      5919 100%    148226 0.04 sec
    Tue Aug 27 01:00:30 2013 : load l_artist_recording
    l_artist_recording               2023359 100%    144153 14.04 sec
    Tue Aug 27 01:00:44 2013 : load l_artist_release
    l_artist_release                  326556 100%    122901 2.66 sec
    Tue Aug 27 01:00:47 2013 : load l_artist_release_group
    l_artist_release_group              3167 100%    133905 0.02 sec
    Tue Aug 27 01:00:47 2013 : load l_artist_url
    l_artist_url                      694876 100%    154327 4.50 sec
    Tue Aug 27 01:00:51 2013 : load l_artist_work
    l_artist_work                     643830 100%    139758 4.61 sec
    Tue Aug 27 01:00:56 2013 : load l_label_label
    l_label_label                       6831 100%    151048 0.05 sec
    Tue Aug 27 01:00:56 2013 : load l_label_recording
    l_label_recording                   7415 100%    208926 0.04 sec
    Tue Aug 27 01:00:56 2013 : load l_label_release
    l_label_release                     1112 100%     60507 0.02 sec
    Tue Aug 27 01:00:56 2013 : load l_label_release_group
    Tue Aug 27 01:00:56 2013 : load l_label_url
    l_label_url                        59095 100%    177395 0.33 sec
    Tue Aug 27 01:00:56 2013 : load l_label_work
    l_label_work                       20079 100%    302887 0.07 sec
    Tue Aug 27 01:00:57 2013 : load l_recording_recording
    l_recording_recording              33065 100%    198358 0.17 sec
    Tue Aug 27 01:00:57 2013 : load l_recording_release
    l_recording_release                  184 100%     14434 0.01 sec
    Tue Aug 27 01:00:57 2013 : load l_recording_release_group
    Tue Aug 27 01:00:57 2013 : load l_recording_url
    l_recording_url                    14226 100%    169510 0.08 sec
    Tue Aug 27 01:00:57 2013 : load l_recording_work
    l_recording_work                 1098044 100%    124000 8.86 sec
    Tue Aug 27 01:01:06 2013 : load l_release_group_release_group
    l_release_group_release_group       4926 100%    101176 0.05 sec
    Tue Aug 27 01:01:06 2013 : load l_release_group_url
    l_release_group_url               244725 100%    195002 1.25 sec
    Tue Aug 27 01:01:07 2013 : load l_release_group_work
    Tue Aug 27 01:01:07 2013 : load l_release_release
    l_release_release                  15259 100%    170079 0.09 sec
    Tue Aug 27 01:01:07 2013 : load l_release_release_group
    Tue Aug 27 01:01:07 2013 : load l_release_url
    l_release_url                     775224 100%    126256 6.14 sec
    Tue Aug 27 01:01:14 2013 : load l_release_work
    Tue Aug 27 01:01:14 2013 : load l_url_url
    Tue Aug 27 01:01:14 2013 : load l_url_work
    l_url_work                         50972 100%    168065 0.30 sec
    Tue Aug 27 01:01:14 2013 : load l_work_work
    l_work_work                        58061 100%    182136 0.32 sec
    Tue Aug 27 01:01:14 2013 : load label
    label                              73345 100%    124767 0.59 sec
    Tue Aug 27 01:01:15 2013 : load label_alias
    label_alias                         7762 100%    109280 0.07 sec
    Tue Aug 27 01:01:15 2013 : load label_alias_type
    label_alias_type                       2 100%       109 0.02 sec
    No data file found for 'label_annotation', skipping
    Tue Aug 27 01:01:15 2013 : load label_gid_redirect
    label_gid_redirect                  2649 100%     94657 0.03 sec
    Tue Aug 27 01:01:15 2013 : load label_ipi
    label_ipi                            685 100%     39707 0.02 sec
    Tue Aug 27 01:01:15 2013 : load label_isni
    label_isni                             1 100%       112 0.01 sec
    No data file found for 'label_meta', skipping
    Tue Aug 27 01:01:15 2013 : load label_name
    label_name                         84727 100%    360387 0.24 sec
    No data file found for 'label_tag', skipping
    Tue Aug 27 01:01:16 2013 : load label_type
    label_type                             8 100%      8820 0.00 sec
    Tue Aug 27 01:01:16 2013 : load language
    language                            7843 100%    500414 0.02 sec
    Tue Aug 27 01:01:16 2013 : load link
    link                               85075 100%    145131 0.59 sec
    Tue Aug 27 01:01:16 2013 : load link_attribute
    link_attribute                     85858 100%    340974 0.25 sec
    Tue Aug 27 01:01:17 2013 : load link_attribute_credit
    Tue Aug 27 01:01:17 2013 : load link_attribute_type
    link_attribute_type                  663 100%     18765 0.04 sec
    Tue Aug 27 01:01:17 2013 : load link_creditable_attribute_type
    link_creditable_attribute_type       615 100%     32979 0.02 sec
    Tue Aug 27 01:01:17 2013 : load link_type
    link_type                            282 100%     11326 0.02 sec
    Tue Aug 27 01:01:17 2013 : load link_type_attribute_type
    link_type_attribute_type             193 100%      8792 0.02 sec
    No data file found for 'editor_collection', skipping
    No data file found for 'editor_collection_release', skipping
    Tue Aug 27 01:01:17 2013 : load medium
    medium                           1314001 100%    126506 10.39 sec
    Tue Aug 27 01:01:27 2013 : load medium_cdtoc
    medium_cdtoc                      676612 100%    152756 4.43 sec
    Tue Aug 27 01:01:32 2013 : load medium_format
    medium_format                         34 100%     14931 0.00 sec
    Tue Aug 27 01:01:32 2013 : load puid
    puid                             5440683 100%    146615 37.11 sec
    Tue Aug 27 01:02:09 2013 : load recording
    recording                       12610047 100%    122960 102.55 sec
    No data file found for 'recording_annotation', skipping
    Tue Aug 27 01:03:52 2013 : load recording_gid_redirect
    recording_gid_redirect           1049366 100%    126349 8.31 sec
    No data file found for 'recording_meta', skipping
    Tue Aug 27 01:04:00 2013 : load recording_puid
    recording_puid                   5974623 100%    148631 40.20 sec
    No data file found for 'recording_tag', skipping
    Tue Aug 27 01:04:41 2013 : load release
    release                          1183537 100%     88711 13.34 sec
    No data file found for 'release_annotation', skipping
    Tue Aug 27 01:04:54 2013 : load release_country
    release_country                   956352 100%    236564 4.04 sec
    Tue Aug 27 01:04:59 2013 : load release_gid_redirect
    release_gid_redirect              106967 100%    167389 0.64 sec
    Tue Aug 27 01:04:59 2013 : load release_group
    release_group                     976187 100%    100176 9.74 sec
    No data file found for 'release_group_annotation', skipping
    Tue Aug 27 01:05:09 2013 : load release_group_gid_redirect
    release_group_gid_redirect        109747 100%    180931 0.61 sec
    No data file found for 'release_group_meta', skipping
    No data file found for 'release_group_tag', skipping
    Tue Aug 27 01:05:10 2013 : load release_group_primary_type
    release_group_primary_type             5 100%       299 0.02 sec
    Tue Aug 27 01:05:10 2013 : load release_group_secondary_type
    release_group_secondary_type           9 100%      3333 0.00 sec
    Tue Aug 27 01:05:10 2013 : load release_group_secondary_type_join
    release_group_secondary_type_j    261604 100%    290400 0.90 sec
    Tue Aug 27 01:05:11 2013 : load release_label
    release_label                     793959 100%    131617 6.03 sec
    No data file found for 'release_meta', skipping
    No data file found for 'release_coverart', skipping
    Tue Aug 27 01:05:17 2013 : load release_name
    release_name                     1017751 100%    173274 5.87 sec
    Tue Aug 27 01:05:23 2013 : load release_packaging
    release_packaging                      7 100%       460 0.02 sec
    Tue Aug 27 01:05:23 2013 : load release_status
    release_status                         4 100%       493 0.01 sec
    No data file found for 'release_tag', skipping
    Tue Aug 27 01:05:23 2013 : load release_unknown_country
    release_unknown_country            43935 100%    317734 0.14 sec
    Tue Aug 27 01:05:23 2013 : load replication_control
    replication_control                    1 100%       326 0.00 sec
    Tue Aug 27 01:05:23 2013 : load script
    script                               159 100%      9577 0.02 sec
    Tue Aug 27 01:05:23 2013 : load script_language
    script_language                      141 100%    121134 0.00 sec
    No data file found for 'tag', skipping
    No data file found for 'tag_relation', skipping
    Tue Aug 27 01:05:23 2013 : load track
    track                           15124390 100%     88957 170.02 sec
    Tue Aug 27 01:08:13 2013 : load track_gid_redirect
    Tue Aug 27 01:08:13 2013 : load track_name
    track_name                       6851598 100%    164600 41.63 sec
    No data file found for 'medium_index', skipping
    Tue Aug 27 01:08:55 2013 : load url
    url                              1823268 100%     81667 22.33 sec
    Tue Aug 27 01:09:18 2013 : load url_gid_redirect
    url_gid_redirect                    3053 100%     85465 0.04 sec
    Tue Aug 27 01:09:18 2013 : load work
    work                              412907 100%     99436 4.15 sec
    Tue Aug 27 01:09:22 2013 : load work_alias
    work_alias                         54883 100%    150814 0.36 sec
    Tue Aug 27 01:09:22 2013 : load work_alias_type
    work_alias_type                        2 100%       139 0.01 sec
    No data file found for 'work_annotation', skipping
    Tue Aug 27 01:09:22 2013 : load work_attribute
    Tue Aug 27 01:09:22 2013 : load work_attribute_type
    Tue Aug 27 01:09:22 2013 : load work_attribute_type_allowed_value
    Tue Aug 27 01:09:22 2013 : load work_gid_redirect
    work_gid_redirect                 114894 100%    178724 0.64 sec
    No data file found for 'work_meta', skipping
    Tue Aug 27 01:09:23 2013 : load work_name
    work_name                         465319 100%    133914 3.47 sec
    No data file found for 'work_tag', skipping
    Tue Aug 27 01:09:27 2013 : load work_type
    work_type                             24 100%      1584 0.02 sec
    No data file found for 'cover_art_archive.art_type', skipping
    No data file found for 'cover_art_archive.image_type', skipping
    No data file found for 'cover_art_archive.cover_art', skipping
    No data file found for 'cover_art_archive.cover_art_type', skipping
    No data file found for 'cover_art_archive.release_group_cover_art', skipping
    No data file found for 'documentation.l_area_area_example', skipping
    No data file found for 'documentation.l_area_artist_example', skipping
    No data file found for 'documentation.l_area_label_example', skipping
    No data file found for 'documentation.l_area_recording_example', skipping
    No data file found for 'documentation.l_area_release_example', skipping
    No data file found for 'documentation.l_area_release_group_example', skipping
    No data file found for 'documentation.l_area_url_example', skipping
    No data file found for 'documentation.l_area_work_example', skipping
    No data file found for 'documentation.l_artist_artist_example', skipping
    No data file found for 'documentation.l_artist_label_example', skipping
    No data file found for 'documentation.l_artist_recording_example', skipping
    No data file found for 'documentation.l_artist_release_example', skipping
    No data file found for 'documentation.l_artist_release_group_example', skipping
    No data file found for 'documentation.l_artist_url_example', skipping
    No data file found for 'documentation.l_artist_work_example', skipping
    No data file found for 'documentation.l_label_label_example', skipping
    No data file found for 'documentation.l_label_recording_example', skipping
    No data file found for 'documentation.l_label_release_example', skipping
    No data file found for 'documentation.l_label_release_group_example', skipping
    No data file found for 'documentation.l_label_url_example', skipping
    No data file found for 'documentation.l_label_work_example', skipping
    No data file found for 'documentation.l_recording_recording_example', skipping
    No data file found for 'documentation.l_recording_release_example', skipping
    No data file found for 'documentation.l_recording_release_group_example', skipping
    No data file found for 'documentation.l_recording_url_example', skipping
    No data file found for 'documentation.l_recording_work_example', skipping
    No data file found for 'documentation.l_release_group_release_group_example', skipping
    No data file found for 'documentation.l_release_group_url_example', skipping
    No data file found for 'documentation.l_release_group_work_example', skipping
    No data file found for 'documentation.l_release_release_example', skipping
    No data file found for 'documentation.l_release_release_group_example', skipping
    No data file found for 'documentation.l_release_url_example', skipping
    No data file found for 'documentation.l_release_work_example', skipping
    No data file found for 'documentation.l_url_url_example', skipping
    No data file found for 'documentation.l_url_work_example', skipping
    No data file found for 'documentation.l_work_work_example', skipping
    No data file found for 'documentation.link_type_documentation', skipping
    No data file found for 'statistics.statistic', skipping
    No data file found for 'statistics.statistic_event', skipping
    No data file found for 'wikidocs.wikidocs_index', skipping
    Tue Aug 27 01:09:27 2013 : ensuring editor information is present
    Tue Aug 27 01:09:27 2013 : import finished
    Loaded 97 tables (69240455 rows) in 587 seconds
    Tue Aug 27 01:09:27 2013 : Creating primary keys ... (CreatePrimaryKeys.sql)
    Tue Aug 27 01:14:48 2013 : Creating CAA primary keys ... (caa/CreatePrimaryKeys.sql)
    Tue Aug 27 01:14:49 2013 : Creating documentation primary keys ... (documentation/CreatePrimaryKeys.sql)
    Tue Aug 27 01:14:51 2013 : Creating statistics primary keys ... (statistics/CreatePrimaryKeys.sql)
    Tue Aug 27 01:14:52 2013 : Creating wikidocs primary keys ... (wikidocs/CreatePrimaryKeys.sql)
    Tue Aug 27 01:14:52 2013 : Creating search configuration ... (CreateSearchConfiguration.sql)
    Tue Aug 27 01:14:52 2013 : Creating functions ... (CreateFunctions.sql)
    Tue Aug 27 01:14:52 2013 : Creating CAA functions ... (caa/CreateFunctions.sql)
    Tue Aug 27 01:14:53 2013 : Creating indexes ... (CreateIndexes.sql)
    Tue Aug 27 01:31:03 2013 : Creating CAA indexes ... (caa/CreateIndexes.sql)
    Tue Aug 27 01:31:03 2013 : Creating statistics indexes ... (statistics/CreateIndexes.sql)
    Tue Aug 27 01:31:03 2013 : Adding foreign key constraints ... (CreateFKConstraints.sql)
    Tue Aug 27 01:41:44 2013 : Adding CAA foreign key constraints ... (caa/CreateFKConstraints.sql)
    Tue Aug 27 01:41:44 2013 : Adding table constraints ... (CreateConstraints.sql)
    Tue Aug 27 01:47:13 2013 : Setting raw initial sequence values ... (SetSequences.sql)
    Tue Aug 27 01:47:17 2013 : Setting raw initial statistics sequence values ... (statistics/SetSequences.sql)
    Tue Aug 27 01:47:17 2013 : Creating views ... (CreateViews.sql)
    Tue Aug 27 01:47:17 2013 : Creating CAA views ... (caa/CreateViews.sql)
    Tue Aug 27 01:47:17 2013 : Creating triggers ... (CreateTriggers.sql)
    Tue Aug 27 01:47:17 2013 : Creating CAA triggers ... (caa/CreateTriggers.sql)
    Tue Aug 27 01:47:17 2013 : Creating search indexes ... (CreateSearchIndexes.sql)
    Tue Aug 27 01:56:10 2013 : Optimizing database ...
    VACUUM
    Tue Aug 27 02:01:41 2013 : Initialized and imported data into the database.
    Tue Aug 27 02:01:41 2013 : InitDb.pl succeeded