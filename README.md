##Desafio Azure: Configuração de Banco de Dados
O objetivo deste desafio é proporcionar uma experiência prática na configuração de uma instância de banco de dados na Microsoft Azure. Ao completar este laboratório, você aprimorará suas habilidades em aplicar conceitos teóricos em um ambiente real, documentar procedimentos técnicos de forma estruturada e utilizar o GitHub como plataforma para compartilhar seu conhecimento.

##Detalhes da Configuração da Instância de Banco de Dados na Azure

*1. Serviço de Banco de Dados Escolhido
Serviço: Azure SQL Database.

Motivo: O Azure SQL Database foi selecionado por ser um serviço totalmente gerenciado que simplifica a criação e o gerenciamento de bancos de dados relacionais na nuvem. Ele oferece escalabilidade, alta disponibilidade e elimina a necessidade de gerenciar a infraestrutura subjacente (como servidores físicos, sistemas operacionais e patches). É uma opção robusta e familiar para quem trabalha com bancos de dados relacionais, especialmente aqueles com experiência em SQL Server.

*2. Configurações Principais da Instância
Nome do Servidor Lógico: myfreesqldbserver685.database.windows.net. Este é o identificador único e o endpoint para acessar o servidor lógico do Azure SQL Database.

Grupo de Recursos: myFreeDBResourceGroup. Todos os recursos relacionados a este banco de dados foram agrupados logicamente para facilitar o gerenciamento.

Localização: West US 2. A instância foi implantada na região Oeste dos EUA 2, uma escolha que pode impactar a latência para usuários nessa área geográfica e a conformidade de dados.

Administrador do Servidor: MarianaHuth. Este é o usuário principal com privilégios administrativos para gerenciar o servidor lógico.


*3. Configuração de Segurança (Autenticação e Firewall)
As configurações de segurança são cruciais para proteger o acesso ao seu banco de dados.

Autenticação via Microsoft Entra ID:

A configuração do Administrador do Microsoft Entra (anteriormente Azure Active Directory) foi realizada. Isso centraliza o gerenciamento de identidades e acessos, permitindo o uso de credenciais corporativas ou contas Microsoft para autenticação.

O administrador configurado é: huthmariana106_gmail.com#EXT#@huthmariana106gmail.onmicrosoft.com. A presença do #EXT# indica que este é um usuário convidado ou de um tenant externo, o que é uma prática comum para dar acesso a recursos de forma controlada.

A opção "Somente autenticação do Microsoft Entra" está disponível. Habilitar esta opção desabilita a autenticação tradicional baseada em nome de usuário e senha do SQL Server, fortalecendo significativamente a segurança.

A seção "Políticas de acesso do Microsoft Purview" ainda está "Não Governada". Para um ambiente de produção, seria recomendável configurar o Microsoft Purview para governança e conformidade de dados.

Configuração de Rede e Firewall:

O acesso à rede pública está configurado para "Redes selecionadas". Isso significa que o acesso à Internet só é permitido por meio de regras de firewall específicas.

Uma regra de firewall foi adicionada para o endereço IP do cliente (138.94.182.245). Esta regra permite que o dispositivo com este IP público específico se conecte ao banco de dados.

Para permitir o acesso de outros locais ou aplicações, regras de firewall adicionais precisariam ser criadas, especificando os intervalos de IP permitidos.

A opção de configurar o acesso via Redes Virtuais também está presente, permitindo que recursos dentro da Azure (como máquinas virtuais ou contêineres) se conectem ao banco de dados de forma privada.
