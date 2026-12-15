# State of PHP 2026 Survey Results: PHP 8.5 Adoption, Laravel, FrankenPHP, and AI by the Numbers

Every few months the same debate comes back around: PHP is dying, PHP is thriving, everyone moved to Laravel, nobody writes tests, nobody upgrades. The arguments are loud, but they rest on anecdotes, a conference hallway here and a social media thread there. A team deciding whether to upgrade, which runtime to try, or which tools to learn ends up guessing what the rest of the ecosystem is actually doing.

That guessing has a cost. A team can postpone an upgrade because it assumes everyone is still on old versions, skip a testing tool because it seems niche, or ignore a new runtime because nobody it knows uses it. Without real numbers, those decisions follow whoever is loudest rather than what most PHP developers do every day.

On 14 December 2026, The PHP Foundation and JetBrains published the results of the first State of PHP survey[^1], built from the answers of about 6,500 developers. This article goes through the numbers that matter for working PHP developers: which versions are in production, which frameworks and tools lead, how PHP is deployed, how AI fits into daily work, and what the community wants from the language next. It also offers a practical reading of what the data means for day-to-day projects.

## Overview {#overview}

This is an informational roundup, not a build-along tutorial. There is no project to scaffold and no code to run. The goal is to summarize the State of PHP 2026 report clearly, put the key figures side by side, and add context from the PHP and Laravel ecosystem so the numbers are easier to act on. Every figure comes from the two official publications listed in the References section.

### What This Article Covers

- How the survey was run, who answered it, and the caveats that come with the data.
- The headline numbers in one table.
- PHP version usage, upgrade patterns, and what blocks upgrades.
- Framework usage, testing and static analysis tools, and debugging habits.
- Production runtimes and hosting, including interest in FrankenPHP.
- AI tool adoption and how PHP developers feel about AI.
- The language features the community wants and who the respondents are.

### What You'll Learn

- Which PHP versions developers use regularly and how quickly they move to new releases.
- How far ahead Laravel is, and where Symfony, WordPress, and CodeIgniter stand.
- How common Pest, PHPStan, Rector, and Laravel Pint are compared with long-standing tools.
- Why PHP-FPM still dominates production and how much room FrankenPHP has to grow.
- Which AI tools PHP developers use most, and how they expect AI to change their jobs.
- What the data suggests about the long-term health of the PHP community.

### What You'll Need

- No tools or installation. This article is reading only.
- A general familiarity with PHP and at least one PHP framework helps you place the numbers in context.

## About the Survey {#about-the-survey}

Context matters when you read survey numbers, so the methodology comes first. This is the first edition of the survey, run jointly by The PHP Foundation and JetBrains, and the community helped shape the questionnaire[^1]. Answers were collected from June to October 2026. The Foundation hopes to repeat it every year so the ecosystem can track trends over time instead of relying on a single snapshot[^1].

According to the JetBrains report, about 6,500 developers took part, and 6,471 responses remained after filtering[^2]. The responses were weighted across 19 regions using data from the JetBrains Developer Ecosystem Survey, which reduces the distortion that comes from some countries answering in much larger numbers than others[^2].

There is one caveat worth keeping in mind. JetBrains notes that PhpStorm users may be overrepresented among respondents[^2]. That mainly affects the editor and IDE results, but it is a good reason to read every figure as a strong signal rather than an exact census of the PHP world. The anonymized raw dataset is published with the report, so anyone can run their own analysis[^1].

## Key Findings at a Glance {#key-findings-at-a-glance}

Before looking at each topic, the table below collects the headline numbers. Each is explained in more detail in the sections that follow, with the context that keeps it from being misread.

| Topic | Finding |
| --- | --- |
| Most used PHP version | PHP 8.4, used regularly by 57% of respondents |
| PHP 8.5 adoption | Used regularly by 42%, and the target of 33% of migrations in the past year |
| Leading framework | Laravel at 62%, followed by Symfony at 30% |
| Testing | PHPUnit 62%, Pest 26%, and 21% do not write tests |
| Static analysis | PHPStan used by 54% |
| Production runtime | PHP-FPM at 76%, FrankenPHP at 13% |
| Top AI tool at work | Claude and Claude Code at 61% |
| Experience | 73% have used PHP for more than 7 years |

## PHP Versions and Upgrades {#php-versions-and-upgrades}

The version numbers are some of the most encouraging results in the report. Modern PHP clearly dominates: PHP 8.4 is used regularly by 57% of respondents, PHP 8.3 by 44%, and PHP 8.5 by 42%[^2]. Respondents could select more than one version, which makes sense because agencies and consultants often maintain several projects on different versions at once.

The long tail is still there, though. PHP 8.2 is used regularly by 32%, PHP 8.1 by 17%, PHP 8.0 by 11%, and PHP 7.4, which has long since lost official support, by 24%[^2]. Almost one in four developers still touches PHP 7.4 code regularly, which is a reminder of how long legacy applications stay alive in production.

Upgrade speed is better than the stereotype suggests. In the 12 months before the survey, 33% of respondents migrated to PHP 8.5 and 28% migrated to PHP 8.4, while only 20% did not migrate at all[^2]. A large share of the community moves to a new release within its first year. If you have not looked at the newest release yet, the overview of [what's new and changed in PHP 8.6](https://qadrlabs.com/post/php-86-whats-new-and-changed) and the walkthrough of the [PHP 8.5 pipe operator](https://qadrlabs.com/post/php-85-pipe-operator-write-code-that-reads-like-a-recipe) are good places to start.

What holds upgrades back is mostly outside the language itself. The most common challenge is framework dependency or compatibility issues at 53%, followed by legacy or complex codebases at 44% and lack of time or resources at 27%[^2]. Smaller groups point to the risk of regressions or downtime (18%) and insufficient test coverage (17%)[^2]. Those last two are linked: a project without good tests has no safety net when it upgrades, so it postpones the upgrade, and the gap keeps growing.

## Frameworks: Laravel Leads, Symfony Holds {#frameworks-laravel-leads-symfony-holds}

Framework usage confirms what most PHP developers already feel, and the gap is wide. Laravel is used regularly by 62% of respondents, about twice as many as Symfony at 30%[^2]. WordPress follows at 23%, then CodeIgniter at 7% and Yii at 5%, while 15% use some other framework and 8% use none at all[^2].

The Symfony number deserves context. Laravel itself is built on many Symfony components, so a developer who answers "Laravel" is still running Symfony code every day. Symfony's 30% reflects projects that use the full framework directly, which is a strong position for a framework often chosen for large, long-lived applications.

The report also asked what PHP code actually does. Application logic and workflows lead at 76%, followed by integrating with APIs and services at 68% and providing APIs and services at 65%[^2]. Building libraries or frameworks accounts for 44%, user interfaces for 40%, and data processing for 25%[^2]. Integration with AI already appears at 21%, a sign that PHP applications increasingly call language models as part of their normal workflow[^2].

For Laravel teams, the upgrade challenge from the previous section applies directly: framework compatibility is the top blocker. Keeping the framework current is usually the first step that makes PHP upgrades possible. The [Laravel 12 to Laravel 13 upgrade guide](https://qadrlabs.com/post/how-to-upgrade-laravel-12-to-laravel-13-a-step-by-step-guide) shows that process step by step.

## Development Workflow: Testing, Static Analysis, and Debugging {#development-workflow-testing-static-analysis-and-debugging}

The workflow section shows a community that has largely adopted professional tooling, with a few clear gaps. Testing is the best example. PHPUnit is used by 62% of respondents and Pest by 26%[^2]. Smaller groups use Codeception (4%), Behat (3%), Infection (2%), and phpspec (1%), while 6% write tests without a framework[^2].

The uncomfortable number is that 21% of respondents do not write tests at all[^2]. Read it next to the upgrade section, where 17% said insufficient test coverage holds back upgrades, and the cost of skipping tests becomes concrete. For Laravel developers who want to close that gap, [writing Pest tests for a CRUD application](https://qadrlabs.com/post/laravel-13-testing-with-pest-write-tests-for-your-crud-application) is a practical starting point.

Static analysis has gone mainstream. PHPStan is used by 54% of respondents, PHP CS Fixer by 42%, PHP_CodeSniffer by 26%, and Laravel Pint by 24%[^2]. Rector, the automated refactoring tool, reaches 21%, which is notable because Rector is often what teams use to automate the PHP and framework upgrades discussed earlier[^2]. Only 23% use no code quality tool at all[^2].

Debugging habits are more traditional. Dumping values with `var_dump`, `dd`, Ray, or similar tools is used by 83% of respondents, while a step debugger such as Xdebug is used by 47%[^2]. Many developers use both, reaching for a quick dump first and a debugger when the problem gets harder.

Local environments have shifted toward containers. Containerized setups such as Docker, Devcontainers, and DDEV are used by 62%, local stacks such as XAMPP, WAMP, Laravel Valet, or Herd by 55%, and remote development over SFTP or SSH by 26%[^2]. WSL appears at 16% and virtualized environments such as Vagrant at only 5%[^2].

## Deployment: PHP-FPM Still Rules, FrankenPHP Rising {#deployment-php-fpm-still-rules-frankenphp-rising}

Production runtimes show how stable PHP's deployment model still is. PHP-FPM is used by 76% of respondents[^2]. Newer, long-running application servers are still a minority: FrankenPHP at 13%, Laravel Octane at 12%, Swoole at 7%, RoadRunner at 3%, and ReactPHP at 2%[^2]. These options overlap, since Octane can run on top of FrankenPHP, Swoole, or RoadRunner.

The more interesting question is where FrankenPHP goes next. Asked whether they would consider FrankenPHP in production, 13% answered "yes, definitely" and 41% answered "maybe, interested in trying"[^2]. Only 15% leaned against it (12% "probably not" and 3% "definitely not"), while 30% said they were not familiar with FrankenPHP[^2]. In other words, more than half of respondents are open to it, and the largest obstacle is awareness rather than rejection. If you are in that 30%, [Dockerizing Laravel 13 with FrankenPHP](https://qadrlabs.com/post/dockerize-laravel-13-with-frankenphp-a-modern-containerization-approach) is a hands-on way to try it.

Hosting results lean toward servers the team controls. VPS or dedicated servers lead at 64%, public cloud providers such as AWS, Azure, and GCP follow at 41%, and shared hosting is still used by 25%[^2]. Platform-as-a-service products such as Upsun, Laravel Cloud, and Heroku reach 12%, managed PHP hosting such as Cloudways, Kinsta, and Laravel Forge 11%, and serverless 6%[^2]. For teams running their own VPS, a classic Nginx and PHP-FPM setup remains the default; see [installing PHP 8.5 and PHP-FPM on Ubuntu 26.04 for Laravel and Nginx](https://qadrlabs.com/post/how-to-install-php-85-and-php-fpm-from-packagessuryorg-on-ubuntu-2604-for-laravel-and-nginx) for that path.

## Editors and Operating Systems {#editors-and-operating-systems}

The report asked which editor or IDE respondents use for PHP development, separating tools used regularly from the one used most[^2]. PhpStorm comes out on top, followed by Visual Studio Code, with AI-focused editors such as Cursor, Zed, and Google Antigravity forming a smaller group behind them[^2]. This is the section where the PhpStorm bias mentioned earlier matters most, so the ranking is more reliable than the exact size of the lead.

Operating systems show a clear preference for Unix-like environments. Linux is used by 60% of respondents, macOS by 42%, and Windows by 31%, with WSL at 20%[^2]. Combined with the popularity of containers, this suggests most PHP development now happens in environments that closely resemble production servers.

## AI Adoption Among PHP Developers {#ai-adoption-among-php-developers}

AI is no longer an experiment for most PHP developers. Asked which AI tools they use at work, 61% chose Anthropic's Claude or Claude Code, ahead of ChatGPT at 41%, Google Gemini at 27%, Codex at 26%, and GitHub Copilot at 22%[^2]. Cursor (13%) and DeepSeek (11%) complete the list of the most mentioned tools[^2].

Adoption is also an organizational decision, not just a personal one. 34% of respondents say their company has adopted AI extensively across most workflows, and 32% describe partial adoption in some workflows[^2]. Another 19% are at the pilot stage and 12% are exploring, while only 3% report no adoption at all[^2].

Developers' feelings about AI are more measured than the headlines. Only 19% agree that AI will eventually replace developers completely, while 49% disagree[^2]. Opinions are split on whether AI will reduce demand for developers, with 39% agreeing and 34% disagreeing[^2]. There is broad agreement on the practical side: 75% expect employers to require AI skills, 70% think employers should provide AI tools, 70% expect AI to handle tactical tasks while developers focus on strategy, and 78% say AI helps them get up to speed in new domains faster[^2].

AI is also changing how developers learn. AI tools are now the most common resource for keeping up with PHP at 73%, ahead of framework documentation at 64% and php.net at 59%[^2]. The PHP Foundation draws an interesting conclusion from this: AI models are now an audience for PHP documentation too, so the quality of official docs and public PHP code directly affects the answers developers get from AI assistants[^1].

## What Developers Want From PHP {#what-developers-want-from-php}

The feature request results give language contributors a clear signal. The most requested feature is native async support at 46%, followed by typed arrays at 45%, better performance at 42%, and generics at 38%[^2]. A built-in debugger (24%), standardized core library functions (19%), and pattern matching (11%) round out the list[^2].

Frustrations point the same way. The most common complaint is legacy code, backward compatibility, and technical debt at 42%, followed by memory usage, performance, and scalability at 31%, debugging large or old codebases at 29%, and the lack of concurrency at 27%[^2]. Upgrading and deprecations (26%), type system limitations (22%), and inconsistent naming (22%) also appear[^2]. Async support tops the feature list and lack of concurrency appears among the frustrations, which fits the growing interest in long-running runtimes such as FrankenPHP and Octane.

On the classic tension between stability and change, the community sits in the middle. 43% want a balanced approach, 25% lean toward prioritizing backward compatibility (15% strongly, 10% slightly), and 28% lean toward faster evolution (15% slightly, 13% strongly)[^2]. That split explains why every RFC that breaks old behavior sparks long discussions: neither side is a clear majority.

## Who Writes PHP in 2026 {#who-writes-php-in-2026}

The demographics may be the most important part of the report for PHP's long-term future. The community is experienced: 73% of respondents have used PHP for more than 7 years, and 33% have more than 16 years of professional coding experience[^2]. Most learned PHP through personal projects (70%) or on the job (53%), while only 20% learned it at a university or college[^2].

The other side of that experience is age. Only 20% of respondents are under 30, and the largest age group is 40 to 49 at 27%[^2]. The PHP Foundation calls this out directly as an aging community[^1]. Few newcomers today means fewer maintainers, contributors, and senior developers tomorrow, which is why attracting new developers matters as much as shipping new features. The gender balance also remains very uneven, with 94% of respondents identifying as male[^1].

Most PHP work happens in small and mid-sized teams. 72% of respondents work at companies with 2 to 500 people, and 91% work on project teams of 1 to 12 people[^1]. The most common team size is 2 to 7 people at 59%[^2]. Full-stack work is the norm at 73%, and 93% describe their role as developer or programmer, often combined with architect, team lead, or DevOps duties[^2]. Geographically, the largest groups of respondents come from Japan (11%), the United States (10%), Mainland China (7%), and India (6%)[^2].

## What This Means for PHP Developers {#what-this-means-for-php-developers}

Survey numbers are only useful if they change what you do. A few practical conclusions follow from the data, and each applies whether you maintain one application or many.

- **Plan your next upgrade.** Most developers are on PHP 8.3 or newer, and a third moved to PHP 8.5 within a year. If your projects are on PHP 7.4 or 8.1, you are now well behind the community, and the top upgrade blocker, framework compatibility, is easier to handle in small steps than in a single jump.
- **Invest in tests and static analysis.** PHPStan is already used by more than half of respondents, and missing tests are a known upgrade blocker. Adding Pest or PHPUnit tests and running PHPStan at a low level makes every future upgrade cheaper.
- **Evaluate FrankenPHP on a side project.** More than half of respondents are open to it, and lack of awareness is the main barrier. Trying it on a non-critical service is the cheapest way to form your own opinion.
- **Treat AI skills as part of the job.** Three in four respondents expect employers to require AI skills, yet few believe AI will replace developers. Learning to work with AI tools well, and reviewing their output carefully, is the realistic path.

## Conclusion {#conclusion}

The first State of PHP survey replaces a lot of guesswork with data. The picture is of a mature, professional ecosystem that upgrades faster than its reputation suggests, relies heavily on Laravel, and has embraced AI tools, while still carrying legacy code and facing a real challenge in attracting younger developers.

- **Modern PHP dominates.** PHP 8.4 is used by 57% of respondents and PHP 8.5 by 42%, although 24% still work with PHP 7.4.
- **Upgrades are blocked by dependencies, not the language.** Framework compatibility (53%) and legacy codebases (44%) are the biggest obstacles.
- **Laravel leads by a wide margin.** It is used by 62% of respondents, about twice Symfony's 30%.
- **Tooling has matured.** PHPStan reaches 54% and Pest 26%, but 21% of respondents still write no tests.
- **PHP-FPM remains the production default.** It is used by 76%, while FrankenPHP sits at 13% with more than half of respondents open to trying it.
- **AI is part of everyday work.** Claude and Claude Code lead at 61%, and 73% use AI tools to keep up with PHP.
- **Async and typed arrays top the wish list.** Native async (46%) and typed arrays (45%) are the most requested features.
- **The community is aging.** 73% have used PHP for more than 7 years and only 20% are under 30, which makes bringing in new developers a priority.

## References {#references}

[^1]: The State of PHP 2026 Survey Results are In @ [https://thephp.foundation/blog/2026/12/14/the-state-of-php-2026-results-are-in/](https://thephp.foundation/blog/2026/12/14/the-state-of-php-2026-results-are-in/)
[^2]: The State of PHP 2026 @ [https://lp.jetbrains.com/the-state-of-php-2026/](https://lp.jetbrains.com/the-state-of-php-2026/)
