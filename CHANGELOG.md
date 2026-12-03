# Changelog

All notable changes to this project will be documented in this file.

## [0.1.5] - 2026-12-03

### Added
- `AliyunIntelligentCaptcha.verify` accepts `endpoint:` to verify against an explicit endpoint and `region:` (`:cn`, `:sgp`, `:global`) to pick one from `Configuration::DEFAULT_ENDPOINTS`.
- `Configuration.endpoint_for(region)` resolves a region key to its endpoint (unknown regions fall back to the global endpoint).
- `AliyunIntelligentCaptcha.reset_client!` clears the memoized global client.

### Fixed
- Test suite now asserts the `application/x-www-form-urlencoded` request body that the client has sent since 0.1.2 (the test was never updated after that change).
- `Rakefile` gains a `build` task so `bundle exec rake build` produces the gem.

## [0.1.4] - 2026-12-03

### Added
- Support verifying with a custom `endpoint` or a `region` (`cn` / `sgp` / `global`).

## [0.1.3] - 2026-09-02

### Fixed
- `Result#passed?` handles the verify response correctly.

## [0.1.2] - 2026-08-28

### Changed
- Client sends the request body as `application/x-www-form-urlencoded` instead of JSON.

## [0.1.1] - 2026-07-06

### Fixed
- Fix Rails railtie constant resolution by inheriting from `::Rails::Railtie` to avoid namespace collision with `AliyunIntelligentCaptcha::Rails`.

## [0.1.0] - 2026-07-06

### Added
- Initial release.
- Ruby client to call Alibaba Cloud `VerifyIntelligentCaptcha` API.
- Rails integration via railtie and controller helpers.
- Request signing with ACS3-HMAC-SHA256 and Net::HTTP transport.
