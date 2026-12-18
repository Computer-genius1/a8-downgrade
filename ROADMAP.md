# Project Roadmap

This roadmap describes intended work. A checked-off item means the work is complete; it does not imply that every device combination is supported.

## Phase 1 — Project foundations
- [x] Establish project scope and target iOS versions
- [x] Document the proprietary, free-to-use model
- [x] Add initial documentation structure
- [ ] Publish final project branding and visual assets

## Phase 2 — Research and compatibility
- [ ] Confirm exact A8 device identifiers and board configurations
- [ ] Research viable downgrade paths for iOS 8.4.1
- [ ] Research viable downgrade paths for iOS 9.3.5
- [ ] Document prerequisites, limitations, and recovery paths
- [ ] Validate each supported configuration on physical hardware

## Phase 3 — Tool implementation
- [ ] Implement device detection
- [ ] Add preflight checks and clear compatibility results
- [ ] Implement the verified downgrade workflow
- [ ] Add progress reporting and actionable error messages
- [ ] Add safe failure handling and recovery guidance

## Phase 4 — Testing and release
- [ ] Complete end-to-end testing on each listed configuration
- [ ] Publish installation and usage instructions
- [ ] Prepare a versioned release with checksums
- [ ] Publish release notes and known limitations

## Status policy

Until a configuration has been successfully tested and documented, it must be labelled **Planned** or **Unverified**. Do not treat an A8 processor match alone as proof of downgrade compatibility.
