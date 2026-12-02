# <img src="appicons/gymnutshell-tinted-rounded.png" width="56" align="absmiddle" alt="Ícone do Gym Nutshell">&nbsp;&nbsp;Gym Nutshell

**[Read in English](#en-gym-nutshell)**

_Rastreie metas de nutrição, sono, suplementos e libere conquistas._

O Nutshell nasceu da minha rotina de academia. Eu vivo precisando lembrar de bater as metas diárias de proteínas, água, creatina e etc em um só lugar, mas não achei nenhum app que fizesse tudo isso junto.

Durante o dia você rastreia cada meta, incluindo as metas padrões e metas personalizáveis, e recebe notificações ao longo do dia.

Para deixar o app um pouco mais divertido, cada dia completo vira uma conquista temática, com sequências e um calendário do seu progresso.

O app também aprende com o seu histórico e mostra quando o dia pede atenção extra.

## Baixar

- **iPhone, iPad, Apple Watch e Mac:** [App Store](https://apps.apple.com/us/app/gym-nutshell/id6774739305)
- **Android e Wear OS (Versão 1.0):** [GymNutshell-1.0.apk](https://jonathasmotta.com/downloads/GymNutshell-1.0.apk), para instalação direta no aparelho

## Repositórios

| Plataforma | Repositório | Tecnologia |
|---|---|---|
| iOS, iPadOS, watchOS e macOS | [gymnutshell-ios](https://github.com/jonathaxs/gymnutshell-ios) | Swift, SwiftUI e SwiftData |
| Android e Wear OS | [gymnutshell-android](https://github.com/jonathaxs/gymnutshell-android) | Kotlin, Jetpack Compose e Room |

As duas versões são nativas e têm as mesmas funções. O backup em JSON é compatível entre elas, então dá para levar os dados de uma plataforma para a outra.

## O que o app faz

- **Metas do dia:** musculação, cardio, sono, água, calorias, proteína, carboidrato, gordura boa, fibra e creatina, além de metas personalizadas.
- **Metas calculadas para você:** valores recomendados a partir do peso, altura, idade, sexo e objetivo.
- **Conquistas:** o progresso médio do dia vira um de quatro níveis, mostrado com o emoji de um dos 19 temas, e fica registrado em um calendário.
- **Bônus de sequência:** semanas e meses completos nos níveis mais altos rendem pontos extras.
- **No relógio:** app próprio no Apple Watch e no Wear OS, sincronizado com o celular.
- **Widgets** de progresso, calendário e metas.
- **Integração com a saúde:** lê os treinos e registra o sono, pelo Apple Saúde ou pelo Health Connect.
- **Lembretes** por meta, com intervalo configurável.
- **Português do Brasil e English**, com suporte a VoiceOver e TalkBack.

## Mesmo app, duas arquiteturas

| | iOS | Android |
|---|---|---|
| Interface | SwiftUI | Jetpack Compose com Material 3 |
| Padrão | MV, com o estado nas views | MVVM, com ViewModel e StateFlow |
| Módulo compartilhado | Swift Package `GymNutshellCore` | Módulo Gradle `:core` |
| Persistência | SwiftData e UserDefaults | Room e DataStore |
| Saúde | HealthKit | Health Connect |
| Relógio | WatchConnectivity | Wear Data Layer e Tile |
| Widgets | WidgetKit | Glance |
| Lembretes | UserNotifications | WorkManager |

Cada versão segue o jeito recomendado da sua plataforma, em vez de forçar um padrão único.

## Privacidade

Sem cadastro, sem servidores, sem análise de uso e sem anúncios. Os dados ficam no aparelho do usuário. Veja a [política de privacidade](https://jonathasmotta.com/gymnutshell/privacy).

## Autor

Desenvolvido por **Jonathas Motta** ([@jonathaxs](https://github.com/jonathaxs)). Mais projetos em [jonathasmotta.com](https://jonathasmotta.com).

---

# <img src="appicons/gymnutshell-tinted-rounded.png" width="56" align="absmiddle" alt="Gym Nutshell icon">&nbsp;&nbsp;(EN) Gym Nutshell

**[Leia em português](#gym-nutshell)**

_Track nutrition, sleep and supplement goals and unlock achievements._

Nutshell was born from my gym routine. I always need to remember to hit my daily protein, water, creatine, and other goals in one place, but I couldn't find an app that did it all together.

Throughout the day, you track each goal, including the default goals and customizable goals, and get notifications along the way.

To make the app a bit more fun, every completed day becomes a themed achievement, with streaks and a calendar of your progress.

The app also learns from your history and shows when the day calls for extra attention.

## Download

- **iPhone, iPad, Apple Watch and Mac:** [App Store](https://apps.apple.com/us/app/gym-nutshell/id6774739305)
- **Android and Wear OS (Version 1.0):** [GymNutshell-1.0.apk](https://jonathasmotta.com/downloads/GymNutshell-1.0.apk), to install directly on the device

## Repositories

| Platform | Repository | Technology |
|---|---|---|
| iOS, iPadOS, watchOS and macOS | [gymnutshell-ios](https://github.com/jonathaxs/gymnutshell-ios) | Swift, SwiftUI and SwiftData |
| Android and Wear OS | [gymnutshell-android](https://github.com/jonathaxs/gymnutshell-android) | Kotlin, Jetpack Compose and Room |

Both versions are native and have the same features. The JSON backup is compatible between them, so you can take your data from one platform to the other.

## What the app does

- **Daily goals:** weight training, cardio, sleep, water, calories, protein, carbs, healthy fats, fiber and creatine, plus custom goals.
- **Goals calculated for you:** recommended values based on weight, height, age, sex and goal.
- **Achievements:** the day's average progress becomes one of four levels, shown with the emoji of one of 19 themes, and is saved on a calendar.
- **Streak bonuses:** full weeks and months at the highest levels earn extra points.
- **On the watch:** its own app on Apple Watch and Wear OS, synced with the phone.
- **Widgets** for progress, calendar and goals.
- **Health integration:** reads workouts and logs sleep, through Apple Health or Health Connect.
- **Reminders** per goal, with a configurable interval.
- **Brazilian Portuguese and English**, with VoiceOver and TalkBack support.

## Same app, two architectures

| | iOS | Android |
|---|---|---|
| Interface | SwiftUI | Jetpack Compose with Material 3 |
| Pattern | MV, with state in the views | MVVM, with ViewModel and StateFlow |
| Shared module | Swift Package `GymNutshellCore` | Gradle module `:core` |
| Persistence | SwiftData and UserDefaults | Room and DataStore |
| Health | HealthKit | Health Connect |
| Watch | WatchConnectivity | Wear Data Layer and Tile |
| Widgets | WidgetKit | Glance |
| Reminders | UserNotifications | WorkManager |

Each version follows the recommended approach of its own platform, instead of forcing a single pattern.

## Privacy

No sign-up, no servers, no usage analytics and no ads. Data stays on the user's device. See the [privacy policy](https://jonathasmotta.com/gymnutshell/privacy).

## Author

Developed by **Jonathas Motta** ([@jonathaxs](https://github.com/jonathaxs)). More projects at [jonathasmotta.com](https://jonathasmotta.com).
