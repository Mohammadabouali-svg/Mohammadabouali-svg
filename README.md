<h1 align="center">Mohammad Abou Ali</h1>

<p align="center">
  Full-stack web developer · Laravel &amp; React / Angular · Beirut, Lebanon
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohammad-h-abou-ali"><img src="https://img.shields.io/badge/LinkedIn-mohammad--h--abou--ali-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mohammadabouali076@gmail.com"><img src="https://img.shields.io/badge/Email-mohammadabouali076%40gmail.com-1f2937?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/Mohammadabouali-svg/Lebanon_tourism"><img src="https://img.shields.io/badge/Featured-Lebanon__tourism-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Featured project"></a>
</p>

---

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

## About

I build web applications end to end: the database schema, the API on top of it,
and the interface people actually click. Most of my work lives in Laravel on the
back end and React or Angular on the front.

I care about the unglamorous parts that decide whether an app holds up in
production: correct money handling, safe concurrent writes, clear validation,
and tests written before the feature, not after.

## Featured project

### [Lebanon_tourism](https://github.com/Mohammadabouali-svg/Lebanon_tourism)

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

## Tech I work with

<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,js,ts,react,angular,nodejs,py&theme=dark" alt="Languages and frameworks">
</p>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,docker,git,html,css,vscode&theme=dark" alt="Databases and tools">
</p>

## Path so far

| When | What |
|---|---|
| **Sep 2025 – now** | M.Sc. Computer Engineering, Lebanese International University |
| **Nov 2024 – May 2025** | Final-year project: full-stack tourism platform (React + Laravel) |
| **Jun 2024 – Sep 2024** | Full-stack development intern at **Youbee**: Laravel + Angular modules, dashboards, auth flows, API integrations, query and controller optimisation |
| **Sep 2022 – Jun 2025** | B.Sc. Computer Engineering, Lebanese International University |

## What I'm good at

- **Turning a vague feature into a working one.** Plan the data model, write the
  API, wire the UI, then debug until it behaves.
- **Making slow things faster.** At Youbee I spent a good part of my internship
  tightening database queries and trimming Laravel controllers.
- **Working in a team's codebase.** Git branches, code review, agile tickets,
  and asking the right question early instead of guessing.

## Get in touch

Open to full-stack and back-end roles, internships, and freelance work.
The quickest way to reach me is [email](mailto:mohammadabouali076@gmail.com)
or [LinkedIn](https://www.linkedin.com/in/mohammad-h-abou-ali).
