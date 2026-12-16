# Projeto DIO – Simulação de Ransomware e Keylogger com Python

## Sobre o projeto

Este repositório foi desenvolvido como parte de um desafio prático da Digital Innovation One (DIO), com o objetivo de estudar o funcionamento de ameaças digitais como Ransomware e Keylogger utilizando Python.

As atividades foram realizadas com finalidade educacional, em ambiente controlado e utilizando arquivos fictícios, sem dados pessoais ou informações reais.

O projeto também apresenta uma reflexão sobre medidas de prevenção e defesa contra esse tipo de ameaça, abordando ferramentas de proteção, boas práticas de segurança e conscientização dos usuários.

## Objetivos

- Compreender o funcionamento básico de um Ransomware.
- Conhecer o processo de criptografia e descriptografia de arquivos.
- Entender o funcionamento de um Keylogger.
- Conhecer os riscos relacionados à captura e ao envio de informações.
- Identificar técnicas utilizadas por ameaças digitais.
- Refletir sobre estratégias de prevenção, proteção e recuperação de dados.

## Ambiente utilizado

- Sistema operacional: Windows 11.
- Linguagem: Python.
- Editor de código: Visual Studio Code.
- Bibliotecas utilizadas:
  - `cryptography`
  - `pynput`
  - `os`
  - `smtplib`
  - `email`
  - `threading`

**Instalação das bibliotecas utilizadas nas aulas:**

```bash
pip install cryptography
pip install pynput
```

Observação: `os`, `smtplib`, `email` e `threading` fazem parte da biblioteca padrão do Python. Não precisam ser instaladas separadamente.

---

# 1. Ransomware

## Aula 1 – Preparando o ambiente

Foi criada uma pasta principal chamada `Malware`, contendo uma subpasta chamada `test_files`.

Dentro de `test_files`, foram criados dois arquivos fictícios para simular os dados de uma vítima:

- `senhas.txt`: contém senhas fictícias para demonstração.
- `dados_confidenciais.txt`: contém informações sem importância, utilizadas apenas como exemplo.

Estrutura inicial:

```text
Malware/
└── test_files/
    ├── senhas.txt
    └── dados_confidenciais.txt
```

## Aula 2 – Criando o script de Ransomware

Foi desenvolvido o arquivo `ransomware.py`, utilizando a biblioteca `cryptography`, responsável pela criptografia dos arquivos de teste.

A implementação utiliza o módulo Fernet, que oferece criptografia simétrica autenticada.

Principais funções desenvolvidas:

- `gerar_chave()`: gera uma chave de criptografia e salva no arquivo `chave.key`.
- `carregar_chave()`: carrega a chave armazenada.
- `criptografar_arquivo()`: realiza a criptografia do conteúdo de um arquivo.
- `encontrar_arquivos()`: percorre o diretório de testes e identifica os arquivos.
- `criar_mensagem_resgate()`: cria um arquivo de texto com uma mensagem fictícia de resgate.
- `main()`: executa as etapas da simulação.

O script foi configurado para trabalhar com o diretório `test_files`, utilizando exclusivamente os arquivos preparados para o exercício.

## Aula 3 – Executando o Ransomware

O script foi executado pelo terminal integrado do Visual Studio Code:

```powershell
python .\ransomware.py
```

Após a execução, foram observados os seguintes resultados:

- Geração do arquivo `chave.key`.
- Criptografia dos arquivos de teste.
- Criação do arquivo `LEIA ISSO.txt`.
- Exibição de uma mensagem indicando a conclusão da simulação.

A mensagem de resgate utilizada é fictícia e faz parte da demonstração educacional.

## Aula 4 – Descriptografando os arquivos

Para recuperar os arquivos, foi criado o script `descriptografar.py`.

A implementação utiliza novamente a biblioteca `cryptography` e a chave gerada durante a etapa de criptografia.

Principais funções:

- `carregar_chave()`: recupera a chave armazenada em `chave.key`.
- `descriptografar_arquivo()`: realiza a descriptografia de um arquivo.
- `encontrar_arquivos()`: identifica os arquivos existentes no diretório de testes.
- `main()`: executa o processo de recuperação.

Execução pelo terminal:

```powershell
python .\descriptografar.py
```

Após a execução, os arquivos são restaurados ao conteúdo original.

**Observação importante:** a chave utilizada na criptografia é indispensável para a recuperação dos dados. Caso seja perdida ou substituída, os arquivos poderão ficar inacessíveis.

## Estrutura do projeto após a implementação

```text
Malware/
├── test_files/
│   ├── senhas.txt
│   └── dados_confidenciais.txt
├── ransomware.py
├── descriptografar.py
├── chave.key
└── LEIA ISSO.txt
```

---

# 2. Keylogger

## Aula 1 – Conhecendo o Keylogger

Foi apresentada a finalidade de um Keylogger, ferramenta capaz de registrar as teclas pressionadas em um dispositivo.

Esse tipo de programa pode ser utilizado em situações legítimas de monitoramento autorizado, mas também pode ser explorado de forma maliciosa para capturar informações como:

- Senhas.
- Mensagens.
- Dados pessoais.
- Informações digitadas em formulários.
- Conteúdos digitados em outros aplicativos.

Foi criada a pasta `keylogger` para organizar os arquivos relacionados às aulas.

## Aula 2 – Preparando o ambiente

Foi utilizado o Visual Studio Code como ambiente de desenvolvimento.

Também foi apresentada a biblioteca `pynput`, que permite interagir com dispositivos de entrada, como teclado e mouse.

Instalação apresentada na aula:

```bash
pip install pynput
```

## Aula 3 – Criando nosso Keylogger

Foi apresentado o desenvolvimento de um arquivo chamado `keylogger.py`.

A aula demonstrou conceitos como:

- Importação da biblioteca `pynput`.
- Utilização de funções para tratar eventos de teclado.
- Identificação de teclas especiais.
- Tratamento de caracteres digitados.
- Registro de informações em um arquivo de texto chamado `log.txt`.

A atividade demonstrou como um programa pode monitorar eventos de teclado e armazenar os registros.

**Consideração de segurança:** a captura global de teclas pode registrar informações digitadas em outros programas, incluindo senhas e mensagens privadas. Por esse motivo, qualquer demonstração desse tipo deve ser autorizada, visível e restrita a um ambiente próprio de testes.

## Aula 4 – Executando o Keylogger

Foi apresentada a execução do arquivo `keylogger.py` pelo terminal:

```powershell
python .\keylogger.py
```

A aula explicou que, durante a execução, os eventos de teclado podem ser registrados em um arquivo chamado `log.txt`.

O objetivo foi compreender o funcionamento do monitoramento de teclas e a forma como os registros podem ser armazenados.

## Aula 5 – Tornando o Keylogger invisível para o usuário

A aula apresentou o conceito de arquivos com extensão `.pyw` no Windows.

Diferentemente dos arquivos `.py`, os arquivos `.pyw` não abrem automaticamente uma janela de console ao serem executados pelo interpretador Python no Windows.

Essa característica pode ser utilizada indevidamente para dificultar a percepção da execução de um programa.

Entretanto, a ausência da janela de console não significa que o processo seja completamente invisível. Ele ainda pode ser identificado por ferramentas de gerenciamento e monitoramento do sistema operacional.

**Consideração de segurança:** ocultar a execução de ferramentas de captura de teclado sem conhecimento e autorização do usuário representa um risco à privacidade e à segurança das informações.

## Aula 6 – Enviando dados capturados remotamente ao atacante

Foi apresentado o conceito de transmissão remota das informações registradas por um Keylogger.

A aula explicou como dados capturados localmente podem ser enviados para um endereço de e-mail controlado por um atacante.

Esse processo representa uma forma de exfiltração de dados, ou seja, a transferência não autorizada de informações para fora do dispositivo ou da rede.

Entre os riscos estão:

- Exposição de credenciais.
- Roubo de informações pessoais.
- Comprometimento de contas.
- Vazamento de informações confidenciais.

## Aula 7 – Exportando dados em ambiente controlado

A aula apresentou o envio de informações por e-mail utilizando recursos do Python.

Foram abordados os seguintes componentes:

- `smtplib`: comunicação com servidores de e-mail utilizando SMTP.
- `MIMEText`: preparação de mensagens de texto.
- `threading.Timer`: agendamento de uma tarefa para execução após determinado intervalo.
- SMTP: protocolo utilizado para envio de mensagens eletrônicas.

Também foi apresentada a ideia de organizar os registros temporariamente e realizar envios periódicos, com intervalo de 60 segundos no exemplo da aula.

**Observação técnica:** `smtplib` já faz parte da biblioteca padrão do Python. Portanto, não é necessário instalar um pacote chamado `secure-smtplib` para importar esse módulo.

**Consideração de segurança:** credenciais reais de e-mail nunca devem ser inseridas diretamente em códigos publicados no GitHub. Também não se deve realizar captura e transmissão de informações sem autorização.

Para demonstrações de comunicação por e-mail, deve-se utilizar uma mensagem fictícia, escrita manualmente, e uma conta de testes autorizada.

---

# 3. Reflexão sobre Defesa e Prevenção

O desenvolvimento deste projeto permitiu compreender como ameaças como Ransomware e Keylogger podem comprometer a segurança de um computador e a privacidade de seus usuários.

Além de conhecer o funcionamento dessas ferramentas, é importante entender quais medidas podem ser adotadas para prevenir ataques, identificar atividades suspeitas e reduzir os danos caso um incidente aconteça.

## 3.1 Antivírus e ferramentas de proteção

O uso de antivírus e soluções de segurança é uma das primeiras medidas de proteção contra ameaças digitais.

Essas ferramentas podem identificar arquivos maliciosos, comportamentos suspeitos e tentativas de execução de programas potencialmente perigosos.

É importante manter a proteção em tempo real habilitada e atualizar regularmente as definições de segurança.

Entretanto, nenhum antivírus garante proteção absoluta. Algumas ameaças podem explorar vulnerabilidades ou utilizar técnicas que dificultam sua identificação.

## 3.2 Firewall

O firewall atua no controle do tráfego de rede, permitindo ou bloqueando conexões conforme as regras de segurança estabelecidas.

Ele ajuda a reduzir a exposição do computador a conexões não autorizadas e pode contribuir para identificar ou impedir comunicações suspeitas.

Uma configuração adequada de firewall é importante tanto em computadores pessoais quanto em redes corporativas.

Também é necessário revisar as regras de comunicação e evitar liberar conexões sem necessidade.

## 3.3 Sandboxing

Sandboxing é uma técnica que permite executar programas em um ambiente isolado, limitando seu acesso aos recursos do sistema principal.

Essa abordagem é especialmente útil para analisar arquivos suspeitos e estudar o comportamento de aplicações potencialmente maliciosas.

Em atividades de análise de malware, o isolamento ajuda a reduzir o risco de que um programa comprometa arquivos, configurações ou outros dispositivos da rede.

Máquinas virtuais e ambientes de testes isolados podem ser utilizados para essa finalidade, desde que configurados adequadamente.

## 3.4 Conscientização do usuário

O comportamento do usuário também é um fator fundamental para a segurança da informação.

Muitos ataques começam por meio de mensagens fraudulentas, links suspeitos, anexos maliciosos ou instalação de programas de origem desconhecida.

Por isso, é importante:

- Evitar abrir anexos e links de remetentes desconhecidos.
- Baixar programas somente de fontes confiáveis.
- Não compartilhar senhas ou informações confidenciais.
- Utilizar autenticação multifator sempre que possível.
- Desconfiar de mensagens que exigem ações urgentes.
- Manter o sistema operacional e os programas atualizados.
- Não conectar dispositivos USB desconhecidos.

A conscientização reduz a possibilidade de que o próprio usuário facilite a entrada de ameaças no ambiente.

## 3.5 Backups e recuperação de dados

Uma das principais formas de reduzir os danos causados por Ransomware é manter cópias de segurança atualizadas.

Os backups devem ser armazenados de forma segura e, preferencialmente, separados do computador principal.

É importante manter cópias que não possam ser modificadas ou criptografadas diretamente por um programa malicioso em execução no computador.

Também é recomendável testar periodicamente a restauração dos arquivos, garantindo que as cópias realmente possam ser utilizadas em uma situação de emergência.

## 3.6 Monitoramento e atualização dos sistemas

Manter sistemas operacionais, aplicativos e bibliotecas atualizados ajuda a corrigir vulnerabilidades que podem ser exploradas por atacantes.

O monitoramento de processos, conexões de rede e atividades incomuns também pode ajudar na identificação de comportamentos suspeitos.

Em ambientes corporativos, políticas de controle de acesso e privilégios mínimos são importantes para limitar o impacto de possíveis incidentes.

## Reflexão final sobre defesa

A realização deste projeto demonstrou que conhecer o funcionamento de uma ameaça é importante, mas compreender como se proteger contra ela é igualmente necessário.

O Ransomware evidencia a importância de backups, controle de acesso e ferramentas de proteção. Já o Keylogger demonstra os riscos relacionados à privacidade, ao monitoramento indevido e ao vazamento de credenciais.

Não existe uma única ferramenta capaz de garantir segurança completa. A proteção depende da combinação de antivírus, firewall, isolamento de ambientes, atualizações, monitoramento, backups e conscientização dos usuários.

Portanto, a melhor estratégia é trabalhar com prevenção, detecção e recuperação, reduzindo as chances de um ataque e minimizando seus impactos caso ele aconteça.

---

# 4. Conclusão

O desenvolvimento deste projeto proporcionou uma visão prática e conceitual sobre duas categorias de ameaças digitais: Ransomware e Keylogger.

Na parte de Ransomware, foi possível trabalhar com geração de chave, criptografia e descriptografia de arquivos, além da criação de uma mensagem fictícia de resgate.

Na parte de Keylogger, foram estudados os conceitos de captura de teclas, armazenamento de registros, execução sem janela de console e transmissão de informações por e-mail, com atenção aos riscos de privacidade e segurança envolvidos.

O projeto também reforçou a importância das medidas de defesa, demonstrando que a segurança da informação não depende apenas de ferramentas tecnológicas, mas também de boas práticas e conscientização.

A experiência contribuiu para ampliar os conhecimentos em Python, bibliotecas, manipulação de arquivos, criptografia e fundamentos de segurança cibernética.

