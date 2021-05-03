# Testing framework
1. Mocha*
2. Jasmine
3. Tape
4. QUnit
5. Ava
6. Jest

We can use any testing framework, but we should use one.

# Assertion Library
> most popular library is Chai*

# Helper library
1. JSDOM*
> Simulate the browser DOM, Run DOM-related tests without a browser
2. Cheerio
> jQuery for the server, Query virtual DOM using jQuery selectors

# Where to run test
1. Browser
- Karma, Testem
2. Headless Browser
- Headless chrome
3. In-memory DOM
- JSDOM

we are running unit test in node*

# Where do test file belong
1. Centralized
> less "noise" in src folder, deployment confusion, inertia
2. Alongside*
> Easy imports, Clear visibility, convenient to open, no recreation folder structure, easy file moves(relative path remains same)

# When should our test run
1. When you hit save*
> rapid feedback, facilitates TDD, Automatic = low friction, increase visibility