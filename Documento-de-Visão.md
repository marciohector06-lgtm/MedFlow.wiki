Documento de Visão - MedFlow

Introdução
Este documento define a visão geral para o desenvolvimento de um novo software web focado na gestão de fluxo de pacientes em clínicas médicas, denominado MedFlow. O projeto é um MVP focado no mercado de clínicas de pequeno e médio porte.

A motivação do projeto é resolver a ineficiência no processo de pré-consulta: a falta de controle visual da sala de espera e a evasão de pacientes na hora da chamada presencial, gerando estresse e perda financeira.

Contexto de Negócio
Atualmente, o principal gargalo enfrentado pelas clínicas médicas ocorre entre o check-in na recepção e a chamada para o consultório. Para validar este cenário, realizamos entrevistas em campo com duas recepcionistas e uma enfermeira. O paciente, sem previsibilidade de atendimento, costuma se afastar da área de espera. Ao ser chamado pelos métodos atuais (voz ou painéis estáticos), ele frequentemente não está presente.

Essa lacuna impacta diretamente:

Profissionais de saúde: ficam com tempo ocioso forçado aguardando o paciente e sofrem com atrasos na agenda.

Recepção: lida com a sobrecarga de procurar pacientes e remarcar atendimentos de forma manual.

Gestão: fica "cega" em relação a métricas de fluxo operacional.

O mercado carece de soluções ágeis que retenham a atenção do paciente de forma proativa.

Posicionamento

3.1 Declaração do Problema
O problema de: desorganização na fila de espera e evasão de pacientes no momento da chamada.
Afeta: as recepcionistas, médicos, enfermeiros, o administrador da clínica e os pacientes.
Cujo impacto é: estresse operacional no balcão, tempo ocioso forçado no consultório, perda financeira e retrabalho para realocar pacientes ausentes.
Uma solução de sucesso deveria: oferecer previsibilidade visual da fila, notificar os pacientes em seus próprios celulares e permitir pular pacientes ausentes sem travar o fluxo, garantindo o retorno rápido deles ao atendimento.

3.2 Declaração da Visão do Software
Para: clínicas médicas de pequeno a médio porte (foco na recepção e corpo clínico).
Que: sofrem com a desorganização, interrupções constantes de pacientes perguntando o tempo de espera e ociosidade médica por perda de chamadas.
O: MedFlow.
É um: sistema web de gestão de fluxo e pré-triagem.
Que: organiza visualmente a fila de atendimento em tempo real e notifica os pacientes automaticamente via WhatsApp sobre a sua posição e o momento de ir ao consultório.
Diferente de: painéis de senha estáticos em TVs ou chamadas exclusivamente vocais na sala de espera.
Nosso produto: garante que o paciente saiba sua posição de qualquer lugar pelo celular, diminuindo a ansiedade na recepção, e permite que o médico gerencie ausências com um clique sem precisar abandonar a sala.

Descrição das Partes Interessadas

Administrador (Gestor): Dono ou gerente da clínica, focado na eficiência do negócio. Responsabilidades: Aprova a adoção do sistema, garante o financiamento e utiliza os dados para monitorar o desempenho dos setores.

Recepcionista: Profissional da linha de frente que lida com o público. Responsabilidades: Realiza o cadastro de pacientes, insere e organiza prioridades na fila, e gerencia retornos de pacientes ausentes.

Médico / Enfermeira: Profissional de saúde que realiza o atendimento ou triagem. Responsabilidades: Inicia e finaliza atendimentos pelo sistema, acionando o gatilho automático de chamadas, e sinaliza as ausências.

Paciente: Cliente da clínica (Usuário indireto do software). Responsabilidades: Aguarda o atendimento e acompanha as notificações em seu WhatsApp, precisando estar atento ao celular.

Visão Geral do Produto

5.1 Necessidades e Funcionalidades

Necessidade: Agilizar o cadastro na recepção diminuindo erros de digitação.
Funcionalidade: Módulo de cadastro rápido com integração automática à API do ViaCEP.
Prioridade: Alta.
Responsável: A definir.

Necessidade: Visualizar de forma clara a ordem de atendimento e prioridades.
Funcionalidade: Painel Kanban interativo separando os pacientes por setor e status.
Prioridade: Alta.
Responsável: Márcio Henrique.

Necessidade: Avisar o paciente sem precisar procurá-lo na sala de espera.
Funcionalidade: Integração do sistema para disparo de mensagens de texto com a posição na fila e chamada para o consultório.
Prioridade: Alta.
Responsável: Márcio Henrique.

Necessidade: Evitar que a ausência de um paciente paralise o médico.
Funcionalidade: Botão "Paciente Ausente" que remove o paciente da tela do médico e o devolve para o topo da fila da recepção.
Prioridade: Média.
Responsável: A definir.

Necessidade: Configurar os diferentes serviços da clínica e tempos médios.
Funcionalidade: Tela de CRUD para o Administrador cadastrar procedimentos e setores.
Prioridade: Baixa.
Responsável: A definir.

5.2 Requisitos Não Funcionais Preliminares

Banco de Dados Isolado: Utilização do PostgreSQL via Contêiner (Docker) para garantir uniformidade no ambiente de desenvolvimento da equipe. Prioridade: Alta.

Arquitetura em Camadas: Backend desenvolvido em Node.js com Express e Prisma ORM para separação clara de responsabilidades. Prioridade: Alta.

Integração Externa: O sistema requer que o paciente possua o aplicativo WhatsApp ativo para receber as notificações. Prioridade: Alta.

Interface Responsiva: O sistema frontend (React.js) deve ser leve e responsivo, adaptando-se às telas de computadores da recepção e consultórios. Prioridade: Média.