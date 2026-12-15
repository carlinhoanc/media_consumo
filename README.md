# Media Consumo

Aplicativo Flutter para acompanhar o consumo de combustível, veículos, postos e manutenções.

O usuário pode cadastrar veículos e postos, registrar abastecimentos e consultar a média de quilômetros por litro de cada abastecimento.

## Funcionalidades

- Dashboard com acesso rápido às principais áreas
- Cadastro, consulta, edição e exclusão de veículos
- Cadastro, consulta, edição e exclusão de postos
- Registro de abastecimentos com:
  - Quilômetros rodados
  - Litros abastecidos
  - Veículo
  - Posto
  - Data
  - Média calculada em km/L
- Cadastro e acompanhamento de manutenções
- Armazenamento local com SQLite

A média de consumo é calculada pela fórmula:

```text
quilômetros rodados / litros abastecidos
```

## Tecnologias

- Flutter
- Dart
- SQLite (`sqflite`)
- Firebase Core, Auth e Realtime Database — dependências declaradas no projeto
- Android e iOS

## Estrutura do projeto

```text
lib/
├── components/       # Campos e componentes reutilizáveis
├── data/             # Inicialização do banco e operações CRUD
├── models/           # Modelos das entidades
├── screens/          # Telas e navegação por funcionalidade
└── utils/            # Datas, mascaras e dados auxiliares
```

Principais entidades:

- `Veiculo`
- `Posto`
- `Media`
- `Manutencao`

Os dados são organizados em arquivos locais SQLite criados pelos helpers em `lib/data/`. O esquema inicial também está definido em `lib/data/start.dart`.

## Pré-requisitos

- Flutter SDK
- Dart SDK incluído no Flutter
- Um emulador ou dispositivo físico
- Android Studio ou Xcode, dependendo da plataforma

O projeto declara compatibilidade com Dart `>=2.17.0 <4.0.0`.

## Como executar

1. Clone o repositório:

```bash
git clone https://github.com/carlinhoanc/media_consumo.git
cd media_consumo
```

2. Instale as dependências:

```bash
flutter pub get
```

3. Execute o aplicativo:

```bash
flutter run
```

Para selecionar um dispositivo específico:

```bash
flutter devices
flutter run -d <device-id>
```

## Testes

Execute a suíte disponível com:

```bash
flutter test
```

## Gerar versões

### Android

```bash
flutter build apk --release
```

O APK será gerado em `build/app/outputs/flutter-apk/app-release.apk`.

### iOS

A geração do projeto iOS requer macOS:

```bash
flutter build ios --release
```

## Configuração do Firebase

O projeto possui dependências do Firebase, mas não inclui os arquivos de configuração da plataforma:

- Android: `android/app/google-services.json`
- iOS: `ios/Runner/GoogleService-Info.plist`

Adicione os arquivos fornecidos pelo Firebase antes de habilitar recursos de autenticação ou banco remoto.

## Assinatura Android

O projeto contém referências a arquivos de assinatura e configurações de release. Não publique senhas, keystores ou credenciais em repositórios públicos.

Para criar sua própria versão assinada, configure:

- `android/key.properties`
- A localização do arquivo `.jks`
- `keyAlias`
- `keyPassword`
- `storePassword`

## Licença

Este projeto está licenciado sob a [GNU General Public License v3.0](LICENSE).
