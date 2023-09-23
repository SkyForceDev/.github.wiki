**Benvenuto** nella **documentazione** dei **developer**, qui troverai una **guida tecnica** su come sono strutturati i nostri progetti e sulle **competenze necessarie** per lavorare con **noi**.

> Se non sei un **developer** e **non** sei interessato a informazioni **tecniche** non seguire questa guida.

## Frameworks & Packages

Ecco le tecnologie usate da noi:
- Javascript (nodejs) *
- Typescript *
- Mongoose (mongodb) *
- GitHub *
- Git
- Ubuntu (linux)
- Eslint
- Bot
  - Discord.js *
  - discord-hybrid-sharding
- Web
  - React *
  - Next.js *
  - Express *
  - Mantine

> Le tecnologie contrassegnate con un * sono **richieste** per far parte del team, se vuoi lavorare **solo** al bot, **non** è necessario conoscere anche le tecnologie per il **web** e **viceversa**.

## Folder Structure

Questa è la **struttura principale** della [Monorepo](https://github.com/Skyforce-Development/Manager):
```
Manager/
├── apps/
│   ├── activity
│   ├── security
│   ├── streaming
│   └── unity
├── packages/
│   ├── core
│   ├── api
│   └── types
├── .eslintrc.json
├── .gitignore
├── LICENSE
├── manager.json
├── package.json
├── README.md
└── tsconfig.json
```