# Studifire

**Idiomas:** [Português](README.md) | [English](README.en.md)

> Aplicativo mobile de gestão de estudos com IA, offline-first, construído com React Native e Expo.

![Expo](https://img.shields.io/badge/Expo-~53-000020?logo=expo)
![React Native](https://img.shields.io/badge/React_Native-0.79-61DAFB?logo=react)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?logo=sqlite)
![Suítes de teste](https://img.shields.io/badge/su%C3%ADtes_de_teste-44%2F44_passing-brightgreen)
![Testes](https://img.shields.io/badge/testes-266%2F266_passing-brightgreen?logo=jest)
![License](https://img.shields.io/badge/License-ISC-blue)

## Visão geral

O **Studifire** é um aplicativo mobile para organização e acompanhamento de estudos. O usuário cadastra matérias e tópicos, cronometra sessões de estudo (livre ou Pomodoro), recebe lembretes diários, faz quizzes de revisão e acompanha progresso, streak e metas — com todos os dados persistidos localmente.

O projeto foi desenvolvido como Trabalho de Conclusão de Curso (TCC) e explora, na prática, temas relevantes de engenharia mobile: arquitetura modular por domínio, persistência offline com SQLite, integração com API de IA, acessibilidade de recursos nativos e uma suíte de testes automatizados.

## Principais funcionalidades

| Área | Descrição |
|---|---|
| Matérias e tópicos | CRUD completo, fixação de matérias, conclusão de tópicos e geração de tópicos com IA |
| Timer de estudo | Cronômetro livre e Pomodoro, com timer global entre telas e modo foco |
| Chat com IA | Tutor contextual que considera matérias, tempo estudado e streak do usuário |
| Revisão espaçada | Modelo FSRS-lite (dificuldade + vencimento) e quiz pós-sessão |
| Histórico e métricas | Sessões por período, heatmap de atividade e agenda por dia |
| Metas | Meta semanal global e meta individual por matéria |
| Lembretes | Notificação local diária em horário configurável |
| Gamificação | Streak, badges e anel de progresso |
| Tema | Modo claro e escuro persistido |
| Offline-first | Dados 100% locais em SQLite; recursos de IA são opcionais |

## Stack tecnológica

| Camada | Tecnologias |
|---|---|
| Aplicação | React Native 0.79, React 19, Expo ~53, JavaScript |
| Navegação | React Navigation 7 (Stack) |
| Persistência | expo-sqlite (SQL manual + migrações), AsyncStorage |
| Recursos nativos | expo-notifications, expo-image-picker, expo-document-picker, expo-file-system, expo-crypto, expo-linear-gradient, expo-blur, expo-splash-screen, expo-updates |
| UI | react-native-svg, componentes próprios |
| Inteligência artificial | Groq API (modelo padrão `openai/gpt-oss-20b`) |
| Testes | Jest, jest-expo, @testing-library/react-native, sql.js (SQLite em memória) |

## Destaques de engenharia

- **Arquitetura modular por domínio**: separação entre `features/` (regras e telas por domínio), `core/` (infraestrutura de banco e API) e `shared/` (tema, timer e utilitários reutilizáveis).
- **Offline-first**: banco SQLite local com migrações idempotentes e schema versionado; o app funciona sem internet.
- **Qualidade assegurada por testes**: **44 suítes e 266 testes automatizados** cobrindo boot, autenticação, timer, quiz, chat, tema e regras de negócio.
- **Segurança coberta por testes**: validação de sessão, verificação de propriedade dos dados e prevenção de SQL injection possuem testes dedicados.
- **Resiliência**: `ErrorBoundary` global, tratamento de erros estruturados com códigos estáveis e migrações defensivas.
- **UX mobile**: timer global com barra flutuante, modo foco, tutorial de primeiro uso, tema claro/escuro e tratamento completo de permissões de câmera e galeria.
- **Integração com IA opcional**: degradação graciosa quando não há chave de API ou conexão.

## Estrutura do projeto

```
Studifire-2/
├── AGENTS.md                  # Diretrizes de desenvolvimento do projeto
├── .gitignore
├── .opencode/                 # Configuração de ferramentas de desenvolvimento
└── Studify/                   # Aplicativo Expo
    ├── App.js                 # Bootstrap: sessão, tema, splash e navegação
    ├── index.js               # Ponto de entrada (registerRootComponent)
    ├── app.json
    ├── app.config.js
    ├── eas.json
    ├── babel.config.js
    ├── package.json
    ├── assets/                # Ícones e splash usados no build
    ├── img/                   # Imagens da aplicação
    ├── src/
    │   ├── core/              # Banco de dados (SQLite) e cliente da API de IA
    │   ├── features/          # Módulos por domínio (auth, subjects, study, chat, progress, profile, reminders)
    │   ├── shared/            # Tema, timer, hooks, constantes e utilitários
    │   ├── components/        # Componentes de UI reutilizáveis
    │   ├── screens/           # Telas da aplicação
    │   ├── styles/            # Estilos por tela/componente
    │   ├── hooks/             # Hooks reutilizáveis
    │   └── services/          # Camada de acesso a dados
    └── test/                  # Suítes Jest (base e revisão/quiz/planner)
```

## Pré-requisitos

- Node.js 20+ (LTS) e npm
- Celular Android/iOS com o app **Expo Go** instalado, na mesma rede Wi-Fi do computador, **ou** emulador Android
- Opcional: chave de API da Groq para os recursos de IA

## Instalação

```bash
# Clone o repositório
git clone <URL_DO_REPOSITORIO>
cd Studifire-2/Studify

# Instale as dependências
npm install

# Configure as variáveis de ambiente (opcional, para IA)
cp .env.example .env
```

Edite o arquivo `.env`:

```env
EXPO_PUBLIC_GROQ_API_KEY=sua_chave_aqui
EXPO_PUBLIC_GROQ_MODEL=openai/gpt-oss-20b
EXPO_PUBLIC_DB_NAME=studify.db
```

> Sem a chave de API, o aplicativo continua funcionando normalmente; apenas os recursos de IA ficam indisponíveis.

## Como executar

```bash
npx expo start
```

- **Celular**: escaneie o QR Code com o Expo Go.
- **Emulador Android**: pressione `a` no terminal.
- **iOS**: pressione `i` (requer macOS).
- **Limpar cache**: `npx expo start -c`.

## Testes

**Todas as suítes estão verdes.**

| Métrica | Resultado |
|---|---|
| Suítes de teste | **44 / 44 passando** |
| Testes individuais | **266 / 266 passando** |
| Snapshots | 0 |

```bash
npm test          # executa todas as suítes
npm run test:watch
```

```text
Test Suites: 44 passed, 44 total
Tests:       266 passed, 266 total
Snapshots:   0 total
```

## Exemplos de uso

Fluxo principal do aplicativo:

1. **Cadastro/Login** — criação de conta e sessão local.
2. **Nova matéria** — adicione tópicos manualmente ou gere sugestões com IA.
3. **Estudar** — abra a matéria e inicie o timer (livre ou Pomodoro).
4. **Revisar** — realize o quiz dos tópicos vencidos conforme a revisão espaçada.
5. **Acompanhar** — consulte progresso, histórico, heatmap, streak e metas.
6. **Conversar com a IA** — tire dúvidas de estudo com contexto das suas matérias.
7. **Configurar lembretes** — ative a notificação diária no horário desejado.

Consumo dos módulos na nova arquitetura:

```js
import { getSessionUser, useUserId } from '../features/auth';
import { carregarMaterias, criarMateria } from '../features/subjects';
import { gerarQuiz } from '../features/chat';
import { buildWeeklyPlan } from '../features/study';
import { useTheme } from '../shared/theme/ThemeContext';
import { getDb } from '../core/db/client';
```

## Equipe

| Integrante | Função |
|---|---|
| **Gustavo** | Desenvolvedor do aplicativo |
| **Gabriel Rodrigues Melo** | Designer / Documentação |

## Contexto acadêmico

Projeto desenvolvido como Trabalho de Conclusão de Curso (TCC), com foco em desenvolvimento mobile, arquitetura de software e qualidade por meio de testes automatizados.

## Licença

ISC — conforme definido em `Studify/package.json`.
