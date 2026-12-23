# Data dictionary

One CSV per source extract. Dates are ISO, timestamps UTC.

## platforms.csv

Reference list of the six storefronts Jaffle Games publishes on, with the platform family and the storefront's revenue-share (fee) rate. Source of truth for fee logic.

| column | description |
|---|---|
| `platform` | Storefront identifier (steam, playstation, xbox, switch, ios, android). |
| `platform_family` | Grouping of storefronts into pc, console or mobile. |
| `storefront_fee_rate` | Fraction of gross revenue retained by the storefront (e.g. 0.30 = 30%). |

## titles.csv

One row per game in the Jaffle Games portfolio. Carries commercial and production metadata: monetization model, launch date, list price and whether it is live-service.

| column | description |
|---|---|
| `title_id` | Surrogate primary key for a title. |
| `title_name` | Player-facing name of the game. |
| `genre` | Primary genre. |
| `sub_genre` | More specific sub-genre. |
| `monetization_model` | How the title makes money: premium, f2p, or premium_plus_dlc. |
| `launch_date` | Worldwide first-release date of the title. |
| `list_price_usd` | Current premium list price in USD (0 for free-to-play titles). |
| `internal_team` | Studio team that owns the title. |
| `engine` | Game engine the title is built on. |
| `esrb_rating` | ESRB content rating. |
| `is_live_service` | True if the title is operated as an ongoing live-service game. |
| `sunset_date` | Date the title was formally retired, if any. Null for all titles today — whether the underperformer should be sunset is a decision this project supports, not a fact. |
| `_loaded_at` | Batch load timestamp from the source extract (UTC). |

## title_platforms.csv

One row per title/platform release, with the per-platform launch date and store URL.

| column | description |
|---|---|
| `title_id` | Foreign key to raw_titles. |
| `platform` | Foreign key to raw_platforms. |
| `platform_launch_date` | Date the title became available on this platform (>= the title launch_date). |
| `store_page_url` | URL of the title's store page on this platform. |

## skus.csv

One row per purchasable item (cosmetics, currency packs, battle passes, expansions).

| column | description |
|---|---|
| `sku_id` | Surrogate primary key for a purchasable item. |
| `title_id` | Foreign key to raw_titles — the title the SKU belongs to. |
| `sku_name` | Player-facing store name of the item. |
| `sku_category` | Item type: cosmetic, currency_pack, expansion, or battle_pass. |
| `price_usd` | List price of the item in USD. |
| `is_active` | Whether the SKU is currently sellable in-store. |
| `first_available_date` | Date the SKU first went on sale. |

## players.csv

One row per registered player account. Carries acquisition attribution, demographics and lifecycle status. Note: acquisition_channel contains a deliberate dirty spelling ("Paid Social") that staging normalizes.

| column | description |
|---|---|
| `player_id` | Surrogate primary key for a player account. |
| `registered_at` | Account registration timestamp (UTC). |
| `country_code` | ISO-3166 alpha-2 country of the account (raw; may be uppercased/padded). |
| `platform_registered_on` | Storefront the account first registered on. |
| `acquisition_channel` | Marketing channel that acquired the player (organic, paid_social, influencer, store_featured, cross_promo). Contains a deliberate variant spelling. |
| `acquisition_campaign_id` | Foreign key to raw_marketing_spend.campaign_id, when acquired via a paid campaign. |
| `birth_year` | Self-reported birth year, used to derive age bands. |
| `email` | Account email (synthetic example.com addresses). |
| `marketing_opt_in` | Whether the player consented to marketing contact. |
| `account_status` | Current account state: active, dormant, churned, or banned. |
| `last_login_at` | Timestamp of the player's most recent login (UTC). |
| `_loaded_at` | Batch load timestamp from the source extract (UTC). |

## releases.csv

One row per patch or content drop, across all titles, with planned-vs-actual dev days and QA bug counts. Three flagship releases are engineered to matter (see docs/demo-notes.md).

| column | description |
|---|---|
| `release_id` | Surrogate primary key for a release. |
| `title_id` | Foreign key to raw_titles. |
| `app_version` | Semantic version string shipped by this release. |
| `released_at` | Release timestamp (UTC). |
| `release_type` | One of major, minor, hotfix, content_drop, event. |
| `release_notes` | Short human-readable summary of the release. |
| `dev_days_estimated` | Estimated engineering days budgeted for the release. |
| `dev_days_actual` | Actual engineering days spent. |
| `qa_bug_count` | Number of QA-logged bugs associated with the release. |
| `is_rollback` | True if this release rolled back a prior one. |
| `_loaded_at` | Batch load timestamp from the source extract (UTC). |

## play_sessions.csv

One row per play session (event grain). The largest fact seed. Contains deliberate data-quality issues: 3 duplicate session_id rows, ~15 dirty country_code values, 4 sessions with a null end (crash), and 2 idle-session duration outliers.

| column | description |
|---|---|
| `session_id` | Session identifier. NOT unique in raw — 3 duplicate rows exist by design. |
| `player_id` | Foreign key to raw_players. |
| `title_id` | Foreign key to raw_titles. |
| `platform` | Foreign key to raw_platforms — storefront the session ran on. |
| `session_start_at` | Session start timestamp (UTC). |
| `session_end_at` | Session end timestamp (UTC). Null when the client crashed before closing. |
| `duration_seconds` | Session length in seconds. Null when end is null; two idle outliers exist. |
| `device_model` | Device or hardware model string. |
| `app_version` | Client version the session ran on. |
| `country_code` | Country the session originated from (raw; contains dirty values). |
| `levels_completed` | Number of levels/matches completed in the session. |
| `crashed_flag` | True if the client reported a crash during the session. |
| `network_type` | Network the session used (wifi, cellular, ethernet). |
| `_loaded_at` | Batch load timestamp from the source extract (UTC). |

## transactions.csv

One row per monetary transaction. IMPORTANT: transaction_at arrives in America/New_York wall-clock time (every other seed is UTC) and refunds/chargebacks are stored as POSITIVE amounts distinguished only by transaction_type. Staging fixes both.

| column | description |
|---|---|
| `transaction_id` | Surrogate primary key for a transaction. |
| `player_id` | Foreign key to raw_players. |
| `title_id` | Foreign key to raw_titles. |
| `platform` | Foreign key to raw_platforms — storefront the transaction cleared on. |
| `transaction_at` | Transaction timestamp in America/New_York wall-clock (converted to UTC in staging). |
| `transaction_type` | premium_purchase, iap, season_pass, dlc, refund, or chargeback. |
| `sku_id` | Foreign key to raw_skus. Null for premium_purchase (base-game) rows. |
| `gross_amount_usd` | Gross transaction amount in USD, always positive (sign handled downstream). |
| `platform_fee_usd` | Storefront fee withheld on the transaction, in USD. |
| `currency_code` | ISO currency the player was charged in. |
| `local_amount` | Transaction amount in the player's local currency. |
| `payment_method` | Payment instrument used (card, paypal, apple_pay, google_play, platform_wallet). |
| `is_first_purchase` | True if this is the player's first acquisition transaction. |
| `_loaded_at` | Batch load timestamp from the source extract (UTC). |

## high_scores.csv

One row per leaderboard submission, including cheat flags for anti-cheat handling.

| column | description |
|---|---|
| `score_id` | Surrogate primary key for a leaderboard submission. |
| `player_id` | Foreign key to raw_players. |
| `title_id` | Foreign key to raw_titles. |
| `leaderboard_id` | Identifier of the leaderboard the score was submitted to. |
| `score_value` | Raw submitted score. |
| `submitted_at` | Submission timestamp (UTC). |
| `is_verified` | Whether the score passed server-side verification. |
| `flagged_for_cheating` | Whether anti-cheat flagged the submission as suspicious. |
| `_loaded_at` | Batch load timestamp from the source extract (UTC). |

## reviews.csv

One row per store review, with rating, recommendation and playtime at time of review.

| column | description |
|---|---|
| `review_id` | Surrogate primary key for a review. |
| `player_id` | Foreign key to raw_players. |
| `title_id` | Foreign key to raw_titles. |
| `platform` | Storefront the review was left on. |
| `rating` | Star rating, 1 to 5. |
| `review_text_length` | Character length of the review body. |
| `reviewed_at` | Review timestamp (UTC). |
| `is_recommended` | Whether the reviewer recommended the title. |
| `playtime_at_review_hours` | Hours the reviewer had played when they left the review. |

## marketing_spend.csv

One row per campaign-week, with spend and the impression/click/install funnel.

| column | description |
|---|---|
| `campaign_id` | Identifier of the marketing campaign. |
| `title_id` | Foreign key to raw_titles — the title being promoted. |
| `channel` | Acquisition channel of the campaign (paid_social, influencer, store_featured, cross_promo). |
| `week_start_date` | Monday-anchored start of the spend week. |
| `spend_usd` | Media spend for the campaign-week in USD. |
| `impressions` | Ad impressions served. |
| `clicks` | Ad clicks received. |
| `installs` | Attributed installs from the campaign-week. |

