todo-list-app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   ├── assets/
│   │   ├── css/
│   │   │   ├── reset.css
│   │   │   ├── variables.css
│   │   │   └── main.css
│   │   └── icons/
│   ├── js/
│   │   ├── core/
│   │   │   ├── TodoManager.js
│   │   │   ├── StorageService.js
│   │   │   └── EventDispatcher.js
│   │   ├── ui/
│   │   │   ├── TodoRenderer.js
│   │   │   ├── FormHandler.js
│   │   │   └── FilterManager.js
│   │   ├── utils/
│   │   │   ├── helpers.js
│   │   │   ├── validators.js
│   │   │   └── constants.js
│   │   └── app.js
│   └── index.html
├── tests/
│   ├── unit/
│   │   ├── TodoManager.test.js
│   │   └── StorageService.test.js
│   └── integration/
├── docs/
│   ├── API.md
│   └── ARCHITECTURE.md
├── .gitignore
├── .eslintrc.json
├── .prettierrc
├── package.json
├── README.md
├── webpack.config.js (ou vite.config.js)
└── jest.config.**js**


1. # Initialiser le projet
mkdir todo-list-app
cd todo-list-app

# Initialiser Git
git init

# Initialiser npm/yarn
npm init -y

# Structure de base
mkdir -p src/{assets/{css,icons},js/{core,ui,utils},tests/{unit,integration}} docs

Commit Conventionnel
type(scope): description
(Types: feat, fix, docs, style, refactor, test, chore)

[body]

[footer]