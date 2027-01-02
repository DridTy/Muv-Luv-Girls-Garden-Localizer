<p align="center">
  <img src="assets/project-cover.png" alt="Muv-Luv Girls Garden Localizer — PT-BR / Español" width="460">
</p>

<p align="center">
  <a href="README.md"><img src="assets/pt.svg" alt="Português BR" width="150" height="36"></a>
  <a href="README.es.md"><img src="assets/es.svg" alt="Español" width="150" height="36"></a>
</p>

<h1 align="center">Muv-Luv Girls Garden Localizer</h1>

<p align="center">
  <strong>TRADUÇÃO COMUNITÁRIA E GRATUITA · PT-BR / ESPAÑOL · WINDOWS X64 · STEAM + PATCH X / EROLABS X</strong><br>
  <code>v3.0.3</code> <code>COBERTURA E REVISÃO PARCIAIS</code>
</p>

<p align="center">
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/download/v3.0.3/MuvLuv-Girls-Garden-Localizer-v3.0.3-STEAM-EROLABS-PTBR-ES.zip"><strong>⬇ BAIXAR v3.0.3 — ZIP COMPLETO (302 MiB)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/tag/v3.0.3">📦 NOTAS DA VERSÃO</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/issues">💬 RELATAR UM PROBLEMA</a>
</p>

Tradução comunitária de **Muv-Luv Girls Garden** para **português brasileiro e espanhol**. O projeto cobre partes da interface, cenas da história, escolhas e legendas de voz, incluindo conversas do **TALK**. A cobertura e a revisão continuam em andamento.

[Compatibilidade](#-versões-compatíveis) · [Instalação](#-como-instalar) · [Desativar tradução automática](#-desativando-a-tradução-automática)

## 🌸 Novidades da versão 3.0.3

O Localizer agora conta com um sistema de recuperação voltado às atualizações oficiais do Muv-Luv Girls Garden.

### 🛠️ Reparação de menus

A versão Steam recebeu um novo botão chamado **Reparar menus**, desenvolvido para solucionar problemas de interface causados por incompatibilidades entre os arquivos traduzidos e as atualizações oficiais, incluindo conflitos de CRC.

O reparo permite restaurar os arquivos originais da interface e manter o sistema de tradução em memória nas versões compatíveis.

### 🛡️ Proteção contra atualizações

Ao detectar uma versão incompatível, o launcher interrompe a aplicação e orienta o usuário sobre como proceder.

O botão de reparação recebe um destaque visual piscante para facilitar sua localização. Caso a versão ainda não seja suportada, o launcher orientará a verificação de integridade pela Steam.

### 🌐 Tradução e compatibilidade

- Atualização dos arquivos de tradução para Steam e Erolabs.
- Novas entradas de interface em PT-BR e espanhol.
- Preservação do tradutor automático offline.
- Recuperação de instalações anteriores compatíveis.
- Melhorias na identificação de arquivos modificados.

> O sistema de recuperação ajuda a reduzir problemas após atualizações. Novas builds ainda podem exigir uma atualização do Localizer.

## 🎮 Versões compatíveis

| Edição | Versão compatível |
| :--- | :--- |
| **Steam + Patch X** | Build 27665348 com o [Patch X oficial](https://discord.com/channels/1392439567293878282/1560208781613342812) instalado |
| **Erolabs X** | Windows 1.0.82 |

## ✨ Novidades da v3.0.0

A versão 3.0.0 representa uma das maiores evoluções do projeto até o momento, trazendo mudanças significativas na interface, no sistema de atualização e principalmente na forma como os textos do jogo são traduzidos.

Esta atualização reúne também as melhorias desenvolvidas durante a versão 2.0.2.

### 🎨 Novo launcher

O launcher recebeu uma reformulação visual completa.

- Nova identidade visual com fundo personalizado.
- Interface escura com detalhes em turquesa e lilás.
- Novo painel de atualizações.
- Painel dedicado à identificação do jogo e dos mods.
- Indicador de tradução ativa, idioma instalado e data de aplicação.
- Melhor organização dos controles.
- Interface disponível em português e espanhol.
- Melhorias no desempenho durante o redimensionamento da janela.
- Correção de sobreposição de botões e elementos gráficos.

### 🧠 Novo sistema de tradução automática offline

Nas versões anteriores, a tradução automática de textos ausentes dependia da configuração de um motor externo e de modelos locais.

A partir da versão 3.0.0, o próprio pacote acompanha o motor e os modelos necessários para traduzir textos adicionais diretamente no computador.

O sistema processa os componentes de texto do jogo internamente, sem depender de OCR ou capturas de tela.

#### Principais recursos

- Tradução automática do inglês para português brasileiro e espanhol.
- Processamento local utilizando a CPU.
- Funcionamento em segundo plano.
- Cache persistente separado por idioma.
- Reutilização de traduções já processadas.
- Proteção de variáveis, números e formatação.
- Preservação de campos sensíveis, como nomes de jogadores e mensagens de chat.
- Prioridade para as traduções previamente incluídas no projeto.

O sistema dispensa chaves de API, assinaturas e instalação manual do Python.

### 📚 Expansão das traduções

Desde a versão 2.0.1, o dicionário recebeu novas entradas de tradução.

| Conteúdo | Novas entradas |
|---|---:|
| Diálogos e narrações | 682 |
| Legendas de voz | 117 |
| Escolhas de diálogo | 70 |
| Respostas | 16 |
| Publicações | 365 |
| Rótulos de interface | 13 |
| **Total** | **1.263** |

Parte dessas traduções foi preparada automaticamente e permanece em processo de revisão.

### 🖥️ Ampliação da cobertura da interface

O novo sistema também foi desenvolvido para reconhecer textos que anteriormente permaneciam em inglês. Entre os componentes contemplados estão os seguintes.

- Menus e botões.
- Perfis de personagens.
- Descrições de habilidades.
- Objetivos de missões.
- Condições de desbloqueio.
- Eventos e desafios.
- Descrições de itens.
- Diálogos e narrações adicionais.
- Textos com valores dinâmicos e numeração de fases.

#### 📊 Resultados dos testes

Durante o desenvolvimento, foram analisados **27.859 textos únicos em inglês**, considerando o catálogo em inglês, os componentes da interface e as cenas disponíveis localmente. Os testes usaram componentes Unity e cenas reproduzidas antes do login, em cópias isoladas.

Nos testes específicos com textos que ainda apresentavam lacunas de tradução, foram obtidos os seguintes resultados.

| Idioma | Textos analisados | Com substituição de palavras | Resultado |
|---|---:|---:|---:|
| 🇧🇷 Português (Brasil) | 1.864 | 1.520 | 81,5% |
| 🇪🇸 Espanhol | 1.920 | 1.479 | 77,0% |

Esses percentuais representam exclusivamente a amostra de textos pendentes analisados. A cobertura total do jogo permanece desconhecida e algumas substituições ainda precisam de revisão.

O projeto também recebeu melhorias após estudos de outras iniciativas de tradução da comunidade, incluindo a referência russa. A instalação funciona de maneira independente.

<details>
<summary>Histórico: v2.0.1</summary>

- **Steam + Patch X oficial:** suporte à build **27401527**. Corrige os menus que pararam de abrir após a atualização de 15 de dezembro. O botão **Aplicar** detecta os arquivos da tradução anterior e recupera a instalação antes de reaplicar o idioma.
- **Erolabs X:** suporte à versão **1.0.81** para Windows. O Localizer usa o catálogo da própria instalação, então cada edição pode ter um idioma diferente no mesmo PC.
- **Atualização automática do Localizer:** ao abrir, consulta as versões estáveis no GitHub, baixa a nova versão em segundo plano e verifica o SHA-256.
- **Tradução automática de falas:** nos testes desta versão, traduziu uma fala fora do pacote em espanhol na Steam e em português brasileiro no Erolabs. É opcional e usa o perfil local de cada instalação.

</details>

## 🌸 Andamento da tradução

A v2.0.0 adicionou **334 falas e trechos narrados em três roteiros**, incluindo duas cenas da **Rami**. Parte desses textos ainda aguarda revisão.

**v1.0 publicada em 28/11/2026.** A versão reúne menus, falas e conteúdos selecionados, com revisão das telas e frases reportadas durante os testes.

| Conteúdo | Incluído na v1.0, em cada idioma |
| :--- | :--- |
| Interface | Menus, configurações, descrições e avisos, com revisão pontual de rótulos |
| Roteiros selecionados | **1.226 falas e trechos narrados** em 16 cenas, incluindo o prólogo e trechos de Meru’s Cooking |
| Vozes, tela inicial e TALK | **2.753 textos de legendas de voz** |
| Escolhas de cenas | **1.563 opções** |
| Tweety | **5.135 mensagens** e **390 respostas** |
| Incursão no Labirinto | **649 textos** de eventos e relíquias |
| Perfis e informações | Biografias, preferências, títulos e descrições selecionados |

> **O projeto continua em tradução e revisão.** Parte dos textos usa tradução automática e ainda pode conter erros, termos inconsistentes ou problemas de encaixe. As contagens descrevem o conteúdo do pacote, não uma porcentagem de todo o jogo. Ainda há cenas, falas e textos em imagens no idioma original. Novos conteúdos do servidor podem aparecer sem tradução.

Amostras de menus, diálogos, tela inicial e TALK foram testadas em jogo. A próxima etapa é continuar a revisão e ampliar os roteiros cobertos com a ajuda dos relatos dos jogadores.

## 🖥️ Conheça o instalador

<p align="center">
  <img src="https://github.com/user-attachments/assets/174fe7d3-69a1-42b2-849c-98ca75b4799c" alt="Launcher v3.0.0 em português, com seleção de edição e idioma e tradução ativa" width="1000">
</p>

*Captura da v3.0.0. A interface também está disponível em espanhol.*

- **Português (Brasil) / Español:** escolhe o idioma da tradução.
- **Aplicar:** confere a compatibilidade, cria o backup e instala os arquivos.
- **Restaurar tudo:** recupera os originais e desativa a tradução, preservando o Patch X oficial.
- **Reparar menus (Steam):** restaura o catálogo e os pacotes originais, mantendo a tradução em memória se a build for compatível.
- **Atualizações:** consulta versões estáveis e prepara o download em segundo plano.
- **Jogo e mods:** mostra os detalhes da instalação e os mods detectados.
- **Indicador de tradução ativa:** mostra o idioma instalado e a data de aplicação.
- **Tutorial do Patch X / Onde fica Baixar tudo?:** abre as instruções e o guia com capturas.
- **Abrir jogo na Steam / Abrir Erolabs X:** inicia a edição selecionada.

## 🚀 Como instalar

> **Atualizou pela Steam e os menus não abrem?** Veja [como recuperar os menus](#-atualizar-ou-restaurar) antes de tentar usar **Baixar tudo** no jogo.

1. No jogo, abra **Baixar tudo / Download All**. Se houver conteúdo pendente, espere o download terminar. Se aparecer que não há dados para baixar, pode seguir.
2. Feche as duas edições do jogo, extraia o ZIP completo da v3.0.3 em uma nova pasta e abra `MuvLuvGirlsGardenLocalizer.exe`.
3. Escolha a edição e selecione a pasta que contém o executável do jogo. No **Erolabs X**, essa é a pasta onde você extraiu o ZIP oficial.
4. Escolha **Português (Brasil)** ou **Español**, clique em **Aplicar** e aguarde a confirmação **✓ Tradução ativa**.
5. Abra o jogo e mantenha o idioma em **English**.

Para voltar aos arquivos originais, feche o jogo e use **Restaurar tudo** na mesma pasta. Na Steam, se o Localizer detectar o **Cockpit de Renari**, remova o mod antes de aplicar a tradução. O [Localizer v1.0.3](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/tag/v1.0.3) tinha suporte a esse mod na build da época.

**Extraia o ZIP inteiro.** O executável, a configuração, o manifesto, os arquivos de tradução e o runtime precisam ficar juntos. Os arquivos **Source code** gerados automaticamente pelo GitHub não são o instalador.

## 📋 Requisitos e primeira abertura

- **Windows de 64 bits e .NET Framework 4.8.** Se o Windows solicitar esse componente, instale o **Runtime** pela [página oficial da Microsoft](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48).
- **Edição compatível e recursos internos baixados.** Na Steam, o Patch X oficial é obrigatório.
- Espaço livre para extrair o pacote (~302 MiB de download), os modelos locais e o backup dos arquivos originais.
- Internet na primeira abertura: o carregador pode baixar bibliotecas de apoio do Unity e gerar os arquivos de suporte. Aguarde a preparação; em computadores menos potentes, a preparação pode levar **mais de três minutos**.

**Python, Visual Studio, SDK do .NET, cockpit e mods externos não são necessários.** O carregador e o runtime usados pela tradução acompanham o ZIP.

## 🔄 Atualizar ou restaurar

**Na Steam, se uma atualização travar os menus ou causar falhas de tradução:**

1. Feche o jogo e abra o Localizer v3.0.3. Selecione **Steam + Patch X** e confira a pasta do jogo.
2. Clique em **Reparar menus** e siga as orientações. Em uma build compatível, o reparo recupera o catálogo e os pacotes originais da interface, mantendo a tradução em memória; a verificação de CRC continua ativa. Alguns textos podem aparecer em inglês.
3. Para voltar à tradução completa, use **Aplicar** com o jogo fechado. O launcher reconhece os backups anteriores compatíveis e preserva os arquivos novos da Steam.
4. Se quiser jogar em inglês ou os menus impedirem o acesso a **Download All**, use **Restaurar tudo** na v3.0.3; depois conclua os downloads internos e feche o jogo antes de reaplicar.

> **Build desconhecida ou incompatível:** não force a aplicação. Siga a orientação de verificar a integridade dos arquivos pela Steam, confira o Patch X oficial e aguarde uma versão compatível. Preserve os backups.

**Se você vem da v2.0.1 ou anterior**, baixe o [ZIP completo da v3.0.3](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/download/v3.0.3/MuvLuv-Girls-Garden-Localizer-v3.0.3-STEAM-EROLABS-PTBR-ES.zip), extraia em uma nova pasta e siga os passos de instalação acima. Não é necessário instalar a v2.0.2 antes.

O launcher consulta automaticamente as versões estáveis no GitHub e baixa os pacotes compatíveis em segundo plano. Verifica o SHA-256, prepara a nova versão em uma pasta separada e preserva a anterior se o download for interrompido. Quando estiver pronta, clique em **Abrir nova versão** ou reabra pelo mesmo executável ou atalho. **Atualizar o launcher não atualiza a tradução instalada:** feche o jogo e clique em **Aplicar**.

Para desfazer, feche o jogo e clique em **Restaurar tudo**. **Preserve o backup criado pelo instalador** enquanto a tradução estiver aplicada. Se uma instalação da tradução estiver incompleta, restaure e aplique novamente a partir de uma extração completa.

Se o jogo atualizar e o instalador indicar incompatibilidade, consulte as [versões do projeto](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases). Confira **Download All** novamente após atualizações do jogo.

## 🛡️ Compatibilidade e segurança da instalação

Foram mantidos os mecanismos de proteção desenvolvidos nas versões anteriores.

- Verificação da versão do jogo antes da instalação.
- Identificação de arquivos incompatíveis.
- Detecção de instalações anteriores.
- Recuperação de arquivos originais compatíveis.
- Preservação dos backups.
- Identificação de outros mods instalados.
- Separação das configurações entre Steam e Erolabs.

Se for mover o jogo, restaure primeiro e reaplique na nova pasta.

## ⚙️ Desativando a tradução automática

Caso prefira utilizar exclusivamente as traduções incluídas no dicionário, feche o jogo e crie um arquivo vazio chamado `desativar-auto.txt` dentro desta pasta do jogo.

```text
.DridTy_GG_Native\BepInEx\plugins\DridTy.GirlsGarden
```

Para reativar a tradução automática, remova o arquivo e reinicie o jogo. As respostas ficam salvas por idioma em `.DridTy_GG_Native/Auto300`. O perfil antigo é preservado, mas não é mais utilizado.

## ⚠️ Observações importantes

- A tradução ainda está em desenvolvimento.
- Textos inéditos podem permanecer em inglês durante alguns segundos ou até a próxima exibição.
- Traduções automáticas podem apresentar erros de contexto, gênero e terminologia. Confira os dados de compra no idioma original.
- Textos incorporados em imagens podem permanecer no idioma original.
- O processamento automático pode aumentar o consumo de CPU e memória.
- A preparação inicial pode levar mais de três minutos em computadores menos potentes.
- A instalação inicial poderá precisar de conexão para obter bibliotecas do Unity.
- Atualizações futuras do jogo podem exigir novas adaptações do Localizer.

## ✅ Testes e arquivos do lançamento

Os testes históricos do [pacote v3.0.0](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/tag/v3.0.0), registrados em `TESTES.json`, foram realizados antes do login em cópias isoladas do Windows, nos dois idiomas e nas duas edições. Incluem instalação, conferência de arquivos, reprodução de cenas e restauração. `COBERTURA.json` detalha a amostra de textos e variantes numéricas. Não equivalem a uma avaliação visual de todas as telas ou a uma validação completa dentro do jogo.

Nos testes documentados da v1.0, a instalação em português e espanhol, troca de idioma, restauração, atualização de versões anteriores e **dez cenários de falha** passaram em cópias isoladas. A primeira geração de arquivos de suporte também foi testada sem Python ou SDK no ambiente de execução. Esses testes não substituem uma validação em um Windows recém-instalado nem a revisão completa dentro do jogo.

As notas da v1.0.8 registram testes de recuperação da instalação Steam, reaplicação nos dois idiomas e restauração dos arquivos originais da build **27082494**. A revisão completa dentro do jogo continua em andamento.

O [arquivo SHA-256 da v3.0.3](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/download/v3.0.3/MuvLuv-Girls-Garden-Localizer-v3.0.3-STEAM-EROLABS-PTBR-ES.zip.sha256) acompanha o lançamento para conferir a integridade do download.

SHA-256 (ZIP): `761e35adf706677af4ff9d5973b68026ec4efdb0b05529365b1905fd1e57902b`

## 💬 Ajude a melhorar

[Envie um relato no GitHub](https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/issues) com o idioma, a versão do instalador, o nome da cena ou menu e uma captura ou frase exata. Informe se ocorreu após atualizar o jogo ou a tradução. Sugestões de tradução também são bem-vindas; não inclua senhas ou dados de acesso.

## ❤️ Créditos

Projeto e identidade visual por [DridTy](https://github.com/DridTy). Obrigado a quem testa, envia capturas e ajuda na revisão.

O pacote utiliza [BepInEx](https://github.com/BepInEx/BepInEx) e [UnityDoorstop](https://github.com/NeighTools/UnityDoorstop). O ponto de tradução das vozes e o ajuste de fonte foram adaptados do [MLGG-EnTL, de sorakee](https://github.com/sorakee/MLGG-EnTL), sob licença MIT. Os avisos e as licenças acompanham a distribuição.

<p align="center">
  <strong>Projeto comunitário, independente e não oficial.</strong><br>
  Muv-Luv Girls Garden, seus personagens e recursos originais pertencem aos respectivos titulares.
</p>

## ❤️ Apoie o projeto

Este projeto é desenvolvido de maneira independente e disponibilizado gratuitamente para a comunidade.

Se você gosta do trabalho e deseja apoiar o desenvolvimento de novas traduções, considere contribuir pelo Ko-fi.

☕ **[Apoie o DridTy no Ko-fi](https://ko-fi.com/dridty)**

Obrigado a todos que acompanham, testam, reportam problemas e ajudam a melhorar o projeto!

**DridTy Traduções — Tornando os jogos mais acessíveis à nossa comunidade.**

<p align="center">
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases/latest">⬇ Versão mais recente</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/DridTy/Muv-Luv-Girls-Garden-Localizer/releases">📦 Todas as versões</a>
  &nbsp;•&nbsp;
  <a href="https://ko-fi.com/dridty">☕ Apoie no Ko-fi</a>
</p>
