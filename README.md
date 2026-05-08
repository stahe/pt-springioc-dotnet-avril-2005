# Spring IoC para .NET

➡️ Curso relacionado: **[Spring IoC para .NET](https://stahe.github.io/pt-springioc-dotnet-avril-2005/)**

Este documento apresenta os princípios da **inversão de controlo (IoC – Inversion of Control)** e a sua implementação no ecossistema **.NET** graças ao framework **Spring.NET**, uma adaptação do framework **Spring** inicialmente concebido para Java. 

O objetivo é mostrar como melhorar o design de aplicações **desacoplando os componentes** e delegando a sua montagem a um contentor de configuração.

---

# Objetivos do documento

Este tutorial tem como objetivos:

- descobrir as possibilidades de **configuração e integração do framework Spring** numa aplicação .NET
- compreender o conceito de **Inversão de Controlo (IoC)**  
- aprender a utilizar a **injeção de dependências (Dependency Injection)** para desacoplar os componentes  
- pôr em prática estes conceitos em **exemplos concretos em VB.NET** 

---

# Contexto

As ideias apresentadas neste documento inspiram-se em grande parte no livro de **Rod Johnson**:

**J2EE Development without EJB (Wrox, 2004)**

Este livro lançou as bases da filosofia do Spring: construir aplicações mais simples, mais modulares e mais fáceis de testar, evitando as pesadas dependências dos frameworks tradicionais.

Já existe um documento semelhante para **Spring / Java**.  
O presente tutorial retoma os mesmos conceitos e **adapta-os à plataforma .NET**. 

---

# Spring.NET

No momento da redação deste documento:
- **Spring.NET** encontra-se na versão **0.6 RC3 (abril de 2005)**
- apenas algumas funcionalidades do Spring Java original foram portadas
- no entanto, as funcionalidades essenciais estão disponíveis:
- **Inversão de controlo (IoC)**
- **Programação Orientada a Aspectos (AOP)**

Este tutorial centra-se principalmente na **IoC**, que constitui o núcleo da filosofia do Spring. 

---

# Princípio: Inversão de Controlo (IoC)

Numa arquitetura clássica, um objeto:

- cria ele próprio as suas dependências;
- controla diretamente os objetos de que necessita

Com **IoC**:

- as dependências são **injetadas por um contentor**
- os componentes tornam-se **fracamente acoplados**
- a configuração é **externalizada**

Isto permite:

- uma **melhor manutenção**
- uma **maior capacidade de teste**
- uma **arquitetura mais flexível**

---

# Exemplos práticos

A parte prática do documento contém vários exemplos que ilustram:

- a configuração de componentes Spring.NET
- a injeção de dependências
- a implementação de objetos de negócio desacoplados

Os exemplos estão escritos em **VB.NET**.

Os testes utilizam o framework **NUnit**, equivalente em .NET ao framework **JUnit** utilizado no ecossistema Java. 

---

# Pré-requisitos

Para seguir os exemplos:

- ambiente **.NET**
- **Spring.NET**
- **NUnit** para a execução de testes unitários

Os anexos do documento explicam:

- onde descarregar estas ferramentas
- como instalá-las

---

# Filosofia do Spring

O principal interesse do Spring não reside apenas nos seus mecanismos técnicos, mas sobretudo na sua **filosofia de design**:

- separação de responsabilidades  
- baixo acoplamento entre componentes  
- configuração externa das dependências  
- arquitetura orientada para testes

Estes princípios permitem projetar aplicações **mais simples, mais modulares e mais robustas**.

