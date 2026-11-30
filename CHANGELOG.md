# [1.1.0](https://github.com/Jaganath-MSJ/CalendarSimple-Native/compare/v1.0.0...v1.1.0) (2026-11-30)

### Bug Fixes

- address the PR [#20](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/20) review: Gregorian dates, Schedule range and scrolling, focus and keys ([e38b89c](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/e38b89c6074cc55e6074aee1a2b39379c8c7fa9d))
- **gestures:** make gestures work from the published package ([e75ac9a](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/e75ac9a4891fa61fc2d6220a23991788ee6e6306))
- **i18n:** show the locale's month and year order on iOS Hermes ([074db88](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/074db88243035ad8a36a83f84b9609857131ca23))
- **recurrence:** never re-expand occurrences; reject weekly BYMONTHDAY ([a935af4](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/a935af4c992e70a463411de8e630041fb8ab2875))
- **web:** let the calendar fit its parent so views scroll ([b55bafc](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/b55bafc917d52255cc79c38a87c01f226e1a3a84))
- **web:** stop BackHandler and native-driver warnings ([8eba785](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/8eba78508d91b5f518fdccbf92dca0ac829c158a))

### Features

- add keyboard navigation on web ([a80a628](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/a80a6288d904d49b805b2b6e63f1456c569100f8))
- add moreEventsOn, weekNumber and testId; fix grid all-day moves, pinch and title order ([ffdb107](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/ffdb10759ca824fd4f6e9feb36a12fea68549772))
- add recurring events ([bca188f](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/bca188f1f9eed51fe749a25b2c49b011a22ef899))
- drag all-day events, move events with keys, take customDays 1–7 ([646d420](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/646d420c136fb92aaff6cbb2e4c34ad8c6b6b0de))
- **gestures:** drag event edges to resize ([b6f8356](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/b6f835631ff4190248a5cc9805923e3d5d9064db))
- **gestures:** drag events to move them ([d4beac5](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/d4beac52d5ce6c01a5b3b38ec21afd283b01c5d3))
- **gestures:** haptic feedback hook ([196e0ed](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/196e0edfbc4053caa1d5bc786b0d41ed1e880e84))
- **gestures:** pinch to zoom the hour height ([fe87c31](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/fe87c317da2c5223e854c357db64832f2ace74b2))
- **i18n:** let apps set month and weekday names ([073de00](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/073de00c8dba0621a3491cb0b0373d8abcb6a87b))
- **schedule:** list every event, as calendar-simple ([ee03b85](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/ee03b854d4746bb5242686210f3efa70e2cb572f))
- **types:** take the event type only from the type argument ([d47b7e7](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/d47b7e7e8487019919e7cdadd6bd7c80dbd466c0))

# 1.0.0 (2026-10-26)

### Bug Fixes

- apply final review before 1.0 ([b238828](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/b238828382be51473633dc88318f06df739afc4b))
- resolve 1.0 known issues and device-check findings ([bf93857](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/bf9385798e810c5656a6f788308723338b45c98c))

### Features

- add all-day banner and schedule view ([d5a9935](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/d5a9935cf347b70e109dd62caa3c20b8286608fd)), closes [#6C](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/6C)
- add Calendar root, onDateRangeChange, period pager and clock hooks ([d48b315](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/d48b315800fc5d6906531a1eaf28e039e36a279e)), closes [#19](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/19) [#11](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/11)
- add loading states and mobile polish ([c75fd10](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/c75fd1086883acdd3c16daf66329307066dfe7ba))
- add theme, generic public types, defaults and calendar contexts ([55e49bc](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/55e49bc179791f66fe52fe029a1fbaf2e4e9db1a)), closes [#13](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/13)
- **core:** add core types, utils, messages, event validation and month grid ([1f62174](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/1f62174b0522367f05a6ec3c6c7bd0b8512acc19)), closes [#8](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/8) [#17C](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/17C)
- **core:** add layouts, reducer, navigation, ranges, titles and drift check ([4242bb4](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/4242bb49f9d993f7343973c2d7dbbf239224255a)), closes [#8](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/8) [#6C](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/6C) [#7](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/7) [#12A](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/12A) [#4](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/4)
- **example:** add example shell, intl check screen and repository guide ([429b088](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/429b0885d3ddef1a8a86d29c72ae608624fcc0e5))
- **example:** redesign the example app as Showcase / Playground / Developer ([31db8a7](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/31db8a79a0f1d25089314b2dbe973fbba3f3382d))
- **header:** add header navigation, pickers, renderHeader and screen-reader support ([ae7bf67](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/ae7bf679ade92c26a17b9e9ef25497b7b3a9eab4)), closes [#12A](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/12A)
- **month:** add month view with chips, phone bars, popover and day sheet ([0e2d1ff](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/0e2d1ff2fe632920f947e43a81fb79165ab66856)), closes [#17C](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/17C) [#10](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/10) [#9](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/9) [#20](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/20)
- **timegrid:** add week, day and custom-days time grids ([0852088](https://github.com/Jaganath-MSJ/CalendarSimple-Native/commit/08520880274ef46d91b6b44730b8d19676cc5ba2)), closes [#14A](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/14A) [#5](https://github.com/Jaganath-MSJ/CalendarSimple-Native/issues/5)
