# PesoLab

### Ambiente de Testes e Simulação de Dispositivos Virtuais

O **PesoLab** é uma aplicação desktop para Windows, desenvolvida em .NET, com o objetivo de centralizar a simulação de dispositivos conectados por comunicação serial, o gerenciamento de portas COM virtuais e o diagnóstico de comunicação.

O projeto tem como foco inicial a simulação de balanças comerciais e a compatibilidade com o ecossistema ACBr, especialmente o componente ACBrBAL.

## Sobre o projeto

Testar aplicações que se comunicam com dispositivos físicos pode ser um desafio quando não há acesso ao equipamento real.

Frequentemente, desenvolvedores precisam recorrer a diferentes ferramentas para criar portas seriais virtuais, simular respostas de dispositivos e inspecionar os dados transmitidos.

O PesoLab busca reunir essas funcionalidades em uma única aplicação, reduzindo a dependência de ferramentas externas e proporcionando um ambiente integrado de desenvolvimento e testes.

## Objetivos

- Simular dispositivos conectados por comunicação serial sem a necessidade de hardware físico.
- Gerenciar pares de portas COM virtuais diretamente pela aplicação.
- Suportar diferentes protocolos de comunicação.
- Monitorar a comunicação serial em tempo real.
- Criar cenários reproduzíveis de simulação.
- Simular falhas de comunicação, timeouts e respostas inesperadas.
- Oferecer uma arquitetura extensível para suportar diferentes tipos de dispositivos.

## Funcionalidades planejadas

- [ ] Gerenciamento de portas COM virtuais.
- [ ] Criação automática de pares de portas virtuais.
- [ ] Configuração manual de peso.
- [ ] Simulação de peso em tempo real.
- [ ] Suporte a diferentes protocolos de balanças.
- [ ] Compatibilidade com ACBrBAL.
- [ ] Monitoramento de comunicação (TX/RX).
- [ ] Inspeção de dados em hexadecimal e ASCII.
- [ ] Criação de cenários automatizados de simulação.
- [ ] Simulação de falhas de comunicação.
- [ ] Gerenciamento de perfis de configuração.

## Arquitetura

O PesoLab utiliza uma arquitetura modular inspirada nos princípios da Clean Architecture.

A solução separa as regras de negócio, os casos de uso, as responsabilidades de infraestrutura e a camada de apresentação.

```text
PesoLab/
├── src/
│   ├── PesoLab.Domain/
│   ├── PesoLab.Application/
│   ├── PesoLab.Infrastructure/
│   └── PesoLab.Desktop/
│
├── tests/
│   ├── PesoLab.Domain.Tests/
│   ├── PesoLab.Application.Tests/
│   └── PesoLab.Infrastructure.Tests/
│
├── docs/
├── installer/
│
├── .editorconfig
├── .gitignore
├── Directory.Build.props
├── Directory.Packages.props
└── PesoLab.sln
```

### Responsabilidades dos projetos

| Projeto | Responsabilidade |
|---|---|
| Domain | Modelos de domínio e regras de negócio. |
| Application | Casos de uso, serviços e abstrações da aplicação. |
| Infrastructure | Comunicação serial, portas virtuais, protocolos e logging. |
| Desktop | Interface gráfica WPF e lógica de apresentação. |
| Tests | Testes automatizados das camadas da aplicação. |

## Tecnologias

| Tecnologia | Finalidade |
|---|---|
| C# | Linguagem principal |
| .NET 10 | Plataforma de desenvolvimento |
| WPF | Interface desktop |
| MVVM | Padrão arquitetural da apresentação |
| CommunityToolkit.Mvvm | Implementação do MVVM |
| System.IO.Ports | Comunicação serial |
| Serilog | Logging estruturado |
| xUnit | Testes automatizados |

A funcionalidade de portas COM virtuais utilizará um driver serial virtual compatível com Windows, integrado ao processo de instalação e gerenciamento da aplicação.

## Roadmap de desenvolvimento

1. **Fundação:** estrutura da solução, domínio e abstrações da aplicação.
2. **Comunicação serial:** infraestrutura de comunicação e configurações seriais.
3. **Portas virtuais:** integração e gerenciamento de portas COM virtuais.
4. **Motor de protocolos:** arquitetura extensível para implementação de protocolos.
5. **Simulação de dispositivos:** simulação de balanças e respostas configuráveis.
6. **Ambiente de testes:** cenários automatizados e diagnóstico de comunicação.
7. **Interface desktop:** desenvolvimento completo da aplicação WPF.
8. **Distribuição:** instalador, documentação e publicação.

## Princípios de desenvolvimento

- Separação de responsabilidades.
- Inversão de dependência.
- Arquitetura extensível para protocolos.
- Testes automatizados.
- Logging estruturado e diagnóstico.
- Código legível e de fácil manutenção.
- Uso consciente de dependências externas.

## Estado do projeto

**Em fase inicial de desenvolvimento.**

O PesoLab encontra-se atualmente na fase de planejamento arquitetural e estruturação da solução. As funcionalidades descritas neste documento são planejadas e ainda não devem ser consideradas implementadas.

## Contribuições

Sugestões, melhorias e contribuições são bem-vindas.

Contribuições devem respeitar os padrões de código, organização e convenções de commits definidos pelo projeto.

## Licença

A licença do projeto será definida antes da primeira versão pública.
