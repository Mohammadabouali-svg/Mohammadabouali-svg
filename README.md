<a href="https://mohammadabouali.vercel.app">
  <img src="assets/hero.svg" width="100%" alt="Mohammad Abou Ali, محمد أبو علي. Full-stack web developer, Laravel and React / Angular, Beirut, Lebanon. Open to backend and full-stack roles.">
</a>

<br>

<p>
  <a href="mailto:mohammadabouali076@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img src="assets/btn-email-light.svg" height="30" alt="Email: mohammadabouali076@gmail.com"></picture></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/mohammad-h-abou-ali"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" height="30" alt="LinkedIn: mohammad-h-abou-ali"></picture></a> &nbsp;·&nbsp; <a href="https://mohammadabouali.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-portfolio-dark.svg"><img src="assets/btn-portfolio-light.svg" height="30" alt="Portfolio: mohammadabouali.vercel.app"></picture></a> &nbsp;·&nbsp; <a href="https://github.com/Mohammadabouali-svg/Lebanon_tourism"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-project-dark.svg"><img src="assets/btn-project-light.svg" height="30" alt="Featured project: Lebanon_tourism"></picture></a>
</p>

```php
<?php

namespace App\Models;

class Developer extends Model
{
    protected $attributes = [
        'name'      => 'Mohammad Abou Ali',
        'based_in'  => 'Beirut, Lebanon',
        'role'      => 'Full-Stack Web Developer',
        'studying'  => 'M.Sc. Computer Engineering @ LIU',
    ];

    protected $casts = [
        'backend'  => ['Laravel', 'PHP', 'Node.js', 'REST APIs'],
        'frontend' => ['React', 'Angular', 'TypeScript'],
        'data'     => ['PostgreSQL', 'MySQL'],
        'shipping' => ['Docker', 'Git'],
    ];

    public function currently(): array
    {
        return [
            'Finishing my master\'s',
            'Hardening Lebanon_tourism: more tests, fewer surprises',
            'Looking for a junior / mid full-stack role',
        ];
    }
}
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-about-dark.svg">
  <img src="assets/h-about-light.svg" width="100%" alt="About">
</picture>

I build web applications end to end: the database schema, the API on top of it,
and the interface people actually click. Most of my work lives in Laravel on the
back end and React or Angular on the front.

I care about the unglamorous parts that decide whether an app holds up in
production: correct money handling, safe concurrent writes, clear validation,
and tests written before the feature, not after.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-project-dark.svg">
  <img src="assets/h-project-light.svg" width="100%" alt="Featured project">
</picture>

<a href="https://github.com/Mohammadabouali-svg/Lebanon_tourism">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/project-dark.svg">
  <img src="assets/project-light.svg" width="100%" alt="Lebanon_tourism. Load test: 10 travelers try 3 times each for a 15-seat departure. 15 confirmed, 15 refused, 0 overbooked.">
</picture>
</a>

A tour booking platform for Lebanon. Travelers book and review tours, approved
operators publish them, and admins moderate the whole thing.

| | |
|---|---|
| **Stack** | Laravel 13 API · React 19 + TypeScript SPA · PostgreSQL · Docker |
| **Roles** | Traveler, tour operator (approval-gated), admin |
| **Money** | Prices stored as integer cents, no floating-point rounding bugs |
| **Bookings** | Row-level locking so two people can't grab the last seat |
| **Workflow** | Test-first: the test describes the behaviour, then the code follows |

Started as my final-year project and kept growing after graduation.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-tech-dark.svg">
  <img src="assets/h-tech-light.svg" width="100%" alt="Tech I work with">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tech-dark.svg">
  <img src="assets/tech-light.svg" width="100%" alt="PHP, Laravel, JavaScript, TypeScript, React, Angular, Node.js, Python, PostgreSQL, MySQL, Docker, Git, HTML, CSS, VS Code">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-path-dark.svg">
  <img src="assets/h-path-light.svg" width="100%" alt="Path so far">
</picture>

| When | What |
|---|---|
| **Sep 2025 – now** | M.Sc. Computer Engineering, Lebanese International University |
| **Nov 2024 – May 2025** | Final-year project: full-stack tourism platform (React + Laravel) |
| **Jun 2024 – Sep 2024** | Full-stack development intern at **Youbee**: Laravel + Angular modules, dashboards, auth flows, API integrations, query and controller optimisation |
| **Sep 2022 – Jun 2025** | B.Sc. Computer Engineering, Lebanese International University |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-strengths-dark.svg">
  <img src="assets/h-strengths-light.svg" width="100%" alt="What I'm good at">
</picture>

- **Turning a vague feature into a working one.** Plan the data model, write the
  API, wire the UI, then debug until it behaves.
- **Making slow things faster.** At Youbee I spent a good part of my internship
  tightening database queries and trimming Laravel controllers.
- **Working in a team's codebase.** Git branches, code review, agile tickets,
  and asking the right question early instead of guessing.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-contact-dark.svg">
  <img src="assets/h-contact-light.svg" width="100%" alt="Get in touch">
</picture>

Open to full-stack and back-end roles, internships, and freelance work.
The quickest way to reach me is [email](mailto:mohammadabouali076@gmail.com)
or [LinkedIn](https://www.linkedin.com/in/mohammad-h-abou-ali).

<p>
  <a href="mailto:mohammadabouali076@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg"><img src="assets/btn-email-light.svg" height="30" alt="Email: mohammadabouali076@gmail.com"></picture></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/mohammad-h-abou-ali"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg"><img src="assets/btn-linkedin-light.svg" height="30" alt="LinkedIn: mohammad-h-abou-ali"></picture></a> &nbsp;·&nbsp; <a href="https://mohammadabouali.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-portfolio-dark.svg"><img src="assets/btn-portfolio-light.svg" height="30" alt="Portfolio: mohammadabouali.vercel.app"></picture></a> &nbsp;·&nbsp; <a href="https://github.com/Mohammadabouali-svg/Lebanon_tourism"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-project-dark.svg"><img src="assets/btn-project-light.svg" height="30" alt="Featured project: Lebanon_tourism"></picture></a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <img src="assets/footer-light.svg" width="100%" alt="Mohammad Abou Ali, Beirut, Lebanon">
</picture>
