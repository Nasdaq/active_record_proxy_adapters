## [Unreleased]

- Drop Ruby 3.2 support [d4e4bc8](https://github.com/Nasdaq/active_record_proxy_adapters/commit/d4e4bc8cd191919698ac09496af64a8cf76c0004)
- Fix stickiness cookie Set-Cookie header for strict HTTP clients [069aa9d](https://github.com/Nasdaq/active_record_proxy_adapters/commit/069aa9d)
- Avoid replica connection checkout/checkin for every read query [4be5c8e](https://github.com/Nasdaq/active_record_proxy_adapters/commit/4be5c8ecf78eedf7999a4f95c98c511ee0b4e466)

## [0.11.0] - 2026-05-11
- Add Ruby 4.0.0 to test matrix [41fed47](https://github.com/Nasdaq/active_record_proxy_adapters/commit/41fed47ec556dd763e5e87b726d2fe59249af0aa)
- Hijack only higher-level active record adapter methods [1d7eae3](https://github.com/Nasdaq/active_record_proxy_adapters/commit/1d7eae3a9c7a75cc4adebe64a1fdc1289205bfe)
- Add ActiveRecord model integration tests [2ab16e1](https://github.com/Nasdaq/active_record_proxy_adapters/commit/2ab16e196410b9985d29a976fb64d58171f483e3)
- Fix cross-pool replica checkin when `:reading` pool_config is swapped mid-flight [58a52a0](https://github.com/Nasdaq/active_record_proxy_adapters/commit/58a52a0)

## [0.10.2, 0.9.3] - 2026-02-26
- Fix middleware context thread variable leak [9f175ff](https://github.com/Nasdaq/active_record_proxy_adapters/commit/9f175ff092151a05b832b0c380e04b32ffc02bde)

## [0.10.1, 0.9.2] - 2026-01-02
- Fix hijacked methods for all supported ActiveRecord versions [bc0501a](https://github.com/Nasdaq/active_record_proxy_adapters/commit/bc0501af613193db4d0e67c44234b8ea6e7038e4)

## [0.10.0] - 2025-12-02

- Add support for ActiveRecord 8.1 [69b2231](https://github.com/Nasdaq/active_record_proxy_adapters/commit/69b2231ccdc1568f67b578ddd4d90030bf89c0b8)
- Drop support for ActiveRecord 7.1.x [d37514d](https://github.com/Nasdaq/active_record_proxy_adapters/commit/d37514d33f949b02ff6779fc975834baa9953b28)
- Use regexp timeout for matching [b1a9408](https://github.com/Nasdaq/active_record_proxy_adapters/commit/b1a9408bc4053bf610e3b13f090b4419a9257adf)

## [0.9.1] - 2025-11-07

- Remove ActiveRecord 7.0 boilerplate [d6eaea4](https://github.com/Nasdaq/active_record_proxy_adapters/commit/d6eaea4fa1f6812a2675eac07752684f8bb2ad59)
- Wrap all database tasks in a writing role block [f4d853b](https://github.com/Nasdaq/active_record_proxy_adapters/commit/f4d853bc10fad9d11a45d39d700f1c529b0fdf57)

## [0.8.1] - 2025-11-07

- Wrap all database tasks in a writing role block [f4d853b](https://github.com/Nasdaq/active_record_proxy_adapters/commit/f4d853bc10fad9d11a45d39d700f1c529b0fdf57)

## [0.9.0] - 2025-10-02

- Add ability to require only core files [fd6f635](https://github.com/Nasdaq/active_record_proxy_adapters/commit/fd6f635b6832c46307d69a4d8c6c2bcc64308cdd)
- Move loading of PostgreSQLProxy to its own Railtie [d9f4b14](https://github.com/Nasdaq/active_record_proxy_adapters/commit/d9f4b14f1200f09da011a150a2f3d29a3454d5ab)
- Move loading of Mysql2Proxy to its own Railtie [3a958e1](https://github.com/Nasdaq/active_record_proxy_adapters/commit/3a958e1816cfac563f078b5ae30b24ac5c161977)
- Move loading of TrilogyProxy to its own Railtie [57f0c25](https://github.com/Nasdaq/active_record_proxy_adapters/commit/57f0c2531a86f74c3e98d5c6be6c473b2f9fe819)
- Move loading of SQLite3Proxy to its own Railtie [81778ce](https://github.com/Nasdaq/active_record_proxy_adapters/commit/81778ce6c2457ae9265884f4ce5152b8dd0ae268)
- Fix connection stickiness for inserts with Trilogy [5746bd4](https://github.com/Nasdaq/active_record_proxy_adapters/commit/5746bd47d0e6eaded4e0a1b0cfc110e401109e45), [ce33e50](https://github.com/Nasdaq/active_record_proxy_adapters/commit/ce33e50ffd0e6b86abcb5c06fba314d2771f6df5)
- Drop support for ActiveRecord 7.0.x [1a3c845](https://github.com/Nasdaq/active_record_proxy_adapters/commit/1a3c84564b03782b27c9be43174df7438383b19f)
- Drop support for Ruby 3.1.x [b5f15b9](https://github.com/Nasdaq/active_record_proxy_adapters/commit/b5f15b9f1500169bd7caccb21444a23fb82b8b74)

## [0.8.0] - 2025-08-28

- Return top of stack role only if it includes the proxy connection class [afbbc50](https://github.com/Nasdaq/active_record_proxy_adapters/commit/afbbc50cc4a793a0266a2d903c76acfc45f8cbbd)
- Wrap regex matching in a `timeout` block to prevent ReDoS [faeca49](https://github.com/Nasdaq/active_record_proxy_adapters/commit/faeca491c42c55476161c845f77dda4ddf2ce893)

## [0.7.2, 0.6.3, 0.5.3] - 2025-08-19

- Fix greedy regexes causing timeout with long SQL writes [f3ddd1e](https://github.com/Nasdaq/active_record_proxy_adapters/commit/f3ddd1e07b80f598f8d315637bd48bfc27c19621)

## [0.7.1] - 2025-08-05

- Fix logic to retrieve log subscriber prefix for replicas [77d2887](https://github.com/Nasdaq/active_record_proxy_adapters/commit/77d2887069a975ec03199168ac57434294273fe2)

## [0.7.0] - 2025-07-30

- Add support for configuring a Context API [1865e65](https://github.com/Nasdaq/active_record_proxy_adapters/commit/1865e65dff9f5e53b36e0795a29c32400315a266)
- Add Rack middleware to store context in session [1bf2b60](https://github.com/Nasdaq/active_record_proxy_adapters/commit/1bf2b6099cbec9b4a362e3d0cb7deb8d2ca5d804)
- Allow separate configuration blocks per database name [4325b0](https://github.com/Nasdaq/active_record_proxy_adapters/commit/4325b09c68fa4f00243a97e790d2d21ef92fc521)

## [0.6.2, 0.5.2, 0.4.8] - 2025-07-21

- Fix Hijackable methods for ActiveRecord 7.1 or greater [97c5dbc](https://github.com/Nasdaq/active_record_proxy_adapters/commit/97c5dbc46ad9ab19ecc21d16cdc79fcea4158378)

## [0.6.1, 0.5.1, 0.4.7] - 2025-06-27

- Bypass proxy when opening a transaction in ActiveRecord 7.0.x [d03adf6](https://github.com/Nasdaq/active_record_proxy_adapters/commit/d03adf61e284cc29f82879aefc4f087a91e01d33)

## [0.6.0] - 2025-06-16

- Add optional support for caching SQL pattern matching [c1f6ff9](https://github.com/Nasdaq/active_record_proxy_adapters/commit/c1f6ff9bb211b1e7b8fea4b138e4c13fb6378cbe)

## [0.5.0] - 2025-05-22

- Add SQLite3ProxyAdapter [e9bb853](https://github.com/Nasdaq/active_record_proxy_adapters/commit/e9bb8536123ee7c14960bf802d43be4c7ce6d1ee)

## [0.4.6, 0.3.6] - 2025-04-28

- Fix loading of non PostgreSQL adapters [1bf5ee9](https://github.com/Nasdaq/active_record_proxy_adapters/commit/1bf5ee9c6a21cb81d928e82b988c0a6e79ff878b)

## [0.4.5, 0.3.5, 0.2.6, 0.1.9] - 2025-03-31

- Fix CTEs for a write being wrongly sent to the replica [551204e](https://github.com/Nasdaq/active_record_proxy_adapters/commit/551204e7a9beec4ce920268bb95203498f49ec61)

## [0.4.4, 0.3.4, 0.2.5, 0.1.8] - 2025-03-19

- Fix ActiveRecord 8 hijacked methods [bef1de4](https://github.com/Nasdaq/active_record_proxy_adapters/commit/bef1de414dbe7c523c32d3f4bce1b266ab3286f1)
- Add Rails 8.0.2 compatibility [f3b2d8c](https://github.com/Nasdaq/active_record_proxy_adapters/commit/f3b2d8c2da266cc5ab4d0e5fe5a8c04d589b661e)

## [0.4.3, 0.3.3, 0.2.4, 0.1.7] - 2025-03-03

- Call verify! on primary connection before running any query against it [0c9bafe](https://github.com/Nasdaq/active_record_proxy_adapters/commit/0c9bafe363280ce32db25e08756e7ff6395c5c91)
- Stick to primary when verifying connection from the pool [00acbac](https://github.com/Nasdaq/active_record_proxy_adapters/commit/00acbacb93a825bb700fdd4901a5b42568236ca2)

## [0.4.2, 0.3.2, 0.2.3, 0.1.6] - 2025-02-25

- Trim down gem size by preventing unnecessary files from packing [6638d26](https://github.com/Nasdaq/active_record_proxy_adapters/commit/6638d26c1e0ff299ac9882caf3953e3572f4668d)

## [0.4.1] - 2025-02-24

- Pack gem without appraisals

## [0.4.0] - 2025-02-24

- Add load hooks for proxy adapters
- Add TrilogyProxyAdapter
- Add Ruby 3.4 to test matrix

## [0.3.1] - 2025-02-12
- Fix Active Record adapters dependency loading [b729f8b](https://github.com/Nasdaq/active_record_proxy_adapters/commit/b729f8bdb517cdc80f348c00e1fe4c5b56b76143)

## [0.3.0] - 2025-01-17

- Add Mysql2ProxyAdapter [7481b79](https://github.com/Nasdaq/active_record_proxy_adapters/commit/7481b79dc93114f9b3b40faa8f3eecce90fe9104)

## [0.2.2, 0.1.5] - 2025-01-02

- Handle PendingMigrationConnection introduced by Rails 7.2 and backported to Rails 7.1 [7935626](https://github.com/Nasdaq/active_record_proxy_adapters/commit/793562694c05d554bad6e14637b34e5f9ffd2fc5)
- Stick to same connection throughout request span [789742f](https://github.com/Nasdaq/active_record_proxy_adapters/commit/789742fd7a33ecd555a995e8a1e1336455caec75)

## [0.2.1] - 2025-01-02

- Fix replica connection pool getter when specific connection name is not found [847e150](https://github.com/Nasdaq/active_record_proxy_adapters/commit/847e150dd21c5bc619745ee1d9d8fcaa9b8f2eea)

## [0.2.0] - 2024-12-24

- Add custom log subscriber to tag queries based on the adapter being used [68b8c1f](https://github.com/Nasdaq/active_record_proxy_adapters/commit/68b8c1f4191388eb957bf12e0f84289da667e940)

## [0.1.4] - 2025-01-02

- Fix replica connection pool getter when specific connection name is not found [88b32a2](https://github.com/Nasdaq/active_record_proxy_adapters/commit/88b32a282b54d420e652f638656dbcf063ac8796)

## [0.1.3] - 2024-12-24

- Fix replica connection pool getter when database configurations have multiple replicas [ea5a339](https://github.com/Nasdaq/active_record_proxy_adapters/commit/ea5a33997da45ac073f166b3fbd2d12426053cd6)
- Retrieve replica pool without checking out a connection [6470ef5](https://github.com/Nasdaq/active_record_proxy_adapters/commit/6470ef58e851082ae1f7a860ecdb5b451ef903c8)

## [0.1.2] - 2024-12-16

- Fix CTE regex matcher [4b1d10b](https://github.com/Nasdaq/active_record_proxy_adapters/commit/4b1d10bfd952fb1f5b102de8cc1a5bd05d25f5e9)

## [0.1.1] - 2024-11-27

- Enable RubyGems MFA [2a71b1f](https://github.com/Nasdaq/active_record_proxy_adapters/commit/2a71b1f4354fb966cc0aa68231ca5837814e07ee)

## [0.1.0] - 2024-11-19

- Add PostgreSQLProxyAdapter [2b3bb9f](https://github.com/Nasdaq/active_record_proxy_adapters/commit/2b3bb9f7359139519b32af3018ceb07fed8c6b33)

## [0.1.0.rc2] - 2024-10-28

- Add PostgreSQLProxyAdapter [2b3bb9f](https://github.com/Nasdaq/active_record_proxy_adapters/commit/2b3bb9f7359139519b32af3018ceb07fed8c6b33)
