# Uni-Duni-Tê — Sistema de gestão para clínica de terapias infantis

![Status: em produção](https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o-22c55e?style=flat-square)
![Uso diário](https://img.shields.io/badge/uso-di%C3%A1rio%20pela%20cl%C3%ADnica-16a34a?style=flat-square)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20RLS-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![LGPD](https://img.shields.io/badge/LGPD-dados%20de%20sa%C3%BAde-7c3aed?style=flat-square)

**Agenda, prontuário, financeiro e nota fiscal** em um só sistema. Plataforma web feita sob medida para o **Uni-Duni-Tê — Núcleo Terapêutico**, clínica multiprofissional de terapias infantis (Terapia Ocupacional, Fonoaudiologia, Psicologia e outras): do pré-cadastro da família até a evolução da sessão, o laudo, o recebimento e o demonstrativo para a nota fiscal.

> 🟢 **EM PRODUÇÃO** · O sistema está **no ar e em uso diário** pela equipe da clínica: direção, recepção, terapeutas e prestadores de serviço, cada um com seu perfil e suas permissões. Os atendimentos, os prontuários e o financeiro da clínica rodam nele todos os dias.

> **Sobre as imagens:** todas as capturas vêm do sistema real, mas preenchido com **dados fictícios**. Crianças, responsáveis, profissionais, telefones, registros clínicos e valores são inventados. Nenhum dado de paciente ou da clínica aparece aqui.
>
> **Código-fonte:** o repositório do sistema é privado, porque ele trata dados de saúde de crianças. Esta página é só uma vitrine do produto, da arquitetura e das práticas de segurança.

![Painel inicial](docs/screenshots/01-painel.png)

---

## Sumário
- [O que o sistema faz](#o-que-o-sistema-faz)
- [Telas](#telas)
- [Prontuário e sigilo profissional](#prontuário-e-sigilo-profissional)
- [Arquitetura](#arquitetura)
- [Segurança e LGPD](#segurança-e-lgpd)
- [Qualidade e publicação](#qualidade-e-publicação)
- [Números do projeto](#números-do-projeto)
- [Sobre mim](#sobre-mim)

---

## O que o sistema faz

| Área | Principais recursos |
|---|---|
| **Agenda** | Agendamentos avulsos e **séries recorrentes**, salas, reposições, status do atendimento (realizado, falta, cancelado com ou sem cobrança), visão por profissional e aviso de evoluções pendentes. |
| **Pacientes** | Cadastro completo com responsáveis, especialidades, serviços vinculados, documentos anexos, status de alta (supervisionada ou definitiva) e data de reavaliação. Histórico de alterações de cada cadastro. |
| **Pré-cadastro** | A clínica gera um **link** e a família preenche os dados e os consentimentos sozinha. A equipe revisa, aprova, rejeita ou restaura o pré-cadastro antes de virar paciente. |
| **Prontuário** | Anamnese, avaliações por tipo e especialidade, evoluções ligadas ao atendimento, mídias e **planos terapêuticos com metas**. Rascunho salvo automaticamente enquanto o profissional escreve. |
| **Relatórios e laudos** | Editor de texto rico, histórico de versões, assinatura do profissional e exportação em **PDF e Word** no papel timbrado da clínica. |
| **Financeiro** | Contas a receber e a pagar, despesas **particulares** (de cada profissional) ou **compartilhadas** (da clínica), fornecedores, categorias, relatórios por período e **envio do relatório para a contabilidade por e-mail**. |
| **Fiscal** | Lançamento mensal por paciente e profissional, com sessões, datas e valores tirados da agenda, e **demonstrativo para emissão de nota fiscal** em PDF e Excel. Texto da nota em modelo por paciente, vencimentos e histórico dos relatórios enviados. |
| **Gestão** | Usuários com perfis (Master, Admin, Secretária, Terapeuta, Prestador de serviço) e **permissões por módulo** (ver, criar, editar, excluir), visibilidade de evoluções entre profissionais, quadro de avisos com confirmação de leitura, importação de dados por planilha e instalação como aplicativo (PWA). |
| **LGPD** | Termo de consentimento obrigatório no cadastro, consentimentos dos responsáveis, página de privacidade e atendimento aos **direitos do titular** (exportação, correção, revogação de consentimento e exclusão de dados), com acompanhamento de cada pedido. |

---

## Telas

**Agenda da semana**, com profissionais, salas, status dos atendimentos e aviso de evoluções pendentes.

![Agenda](docs/screenshots/02-agenda.png)

**Pacientes**, com busca e filtros por situação e especialidade.

![Lista de pacientes](docs/screenshots/03-pacientes.png)

**Ficha do paciente**, com idade, responsável, histórico e próxima consulta, além das abas de agenda, financeiro, prontuário, plano terapêutico e relatórios.

![Ficha do paciente](docs/screenshots/04-ficha-paciente.png)

**Prontuário eletrônico**: linha do tempo de anamneses, avaliações e evoluções, com registros imutáveis e histórico de versões.

![Prontuário](docs/screenshots/05-prontuario.png)

**Sigilo da Psicologia**: o registro da psicóloga aparece na linha do tempo, mas o conteúdo fica restrito à autora.

![Registro sigiloso](docs/screenshots/06-prontuario-sigilo.png)

**Financeiro — contas a receber**, com totais por situação, filtros por período, profissional e especialidade, e exportação em Excel e PDF.

![Financeiro](docs/screenshots/07-financeiro.png)

**Permissões por módulo**: a direção define o que cada pessoa pode ver, criar, editar e excluir.

![Permissões](docs/screenshots/08-permissoes.png)

---

## Prontuário e sigilo profissional

O prontuário foi desenhado para respeitar as regras de cada profissão, e não só para guardar texto:

- **Sigilo da Psicologia (Código de Ética do CFP):** o conteúdo dos registros de psicólogos só é legível pelo próprio autor. Os demais profissionais veem que o registro existe, mas não o texto.
- **Quem vê o quê:** cada profissional vê os próprios registros e os da mesma especialidade; ver os de outra pessoa depende de uma autorização individual dada pela direção.
- **Atendimento = agenda:** a data da evolução é sempre a do agendamento, o que evita divergência entre agenda, prontuário e cobrança.
- **Versões e trilha de acesso:** registros clínicos e laudos guardam o histórico de versões, e os acessos ao prontuário ficam registrados.

---

## Arquitetura

```
Navegador / app instalado (PWA)
        │
        ▼
Cloudflare Workers ── TanStack Start (React 19, SSR + server functions)
        │                    ├── regras de negócio e checagem de permissões no servidor
        │                    ├── geração de PDF, Word e Excel
        │                    └── e-mail transacional (SMTP / Resend)
        ▼
Supabase ── PostgreSQL com Row Level Security · Auth · Storage (documentos e mídias)
```

| Camada | Tecnologias |
|---|---|
| **Front-end** | React 19, TanStack Router, TanStack Query, Tailwind CSS 4, Radix UI, React Hook Form + Zod, Recharts, Tiptap (editor de laudos) |
| **Back-end** | TanStack Start (server functions) rodando em **Cloudflare Workers** |
| **Banco e autenticação** | Supabase: PostgreSQL com **Row Level Security** e funções no banco, Auth e Storage |
| **Documentos** | jsPDF + AutoTable (demonstrativos e relatórios), docx (laudos em Word), SheetJS (planilhas) |
| **Testes** | Playwright (regressão de ponta a ponta), pytest |

---

## Segurança e LGPD

O sistema guarda dados de saúde de crianças, então a segurança foi tratada como requisito desde o início:

- **Controle de acesso em camadas:** perfis e permissões por módulo na interface, checagem no servidor e **Row Level Security** no banco.
- **Autenticação:** troca de senha obrigatória no primeiro acesso, bloqueio temporário após tentativas de login erradas e **logout automático por inatividade**.
- **Auditoria:** trilhas de alteração no financeiro, na agenda, no cadastro de pacientes, nos usuários e permissões e no catálogo, além do registro de acesso ao prontuário.
- **Segredos só no servidor:** chaves administrativas ficam nos segredos do servidor e nunca chegam ao navegador.
- **Revisão segundo a OWASP:** cabeçalhos de segurança (HSTS, proteção contra clickjacking, `nosniff`, Referrer-Policy, Permissions-Policy, CSP), API autenticada com mensagens de erro sem detalhes internos e **auditoria periódica de dependências**.
- **Conteúdo sanitizado:** laudos e textos ricos passam por sanitização de HTML antes de serem exibidos ou exportados.

---

## Qualidade e publicação

- **Regressão automatizada antes de cada publicação:** uma bateria com Playwright abre as telas, os redirecionamentos de login, o menu e os arquivos públicos, e compara a versão nova com a que está no ar. Só publica com **zero diferenças**.
- **Atualização sem interromper quem está usando:** depois de cada publicação, as telas abertas se recarregam sozinhas quando detectam a versão nova, sem tela de erro.
- **Publicação com volta rápida:** cada versão fica registrada e é possível voltar para a anterior em menos de um minuto.

---

## Números do projeto

| | |
|---|---|
| 🟢 Situação | **em produção**, em uso diário pela clínica |
| 🗓️ Desenvolvimento | desde **julho de 2026**, com evolução contínua |
| 🧾 Commits | **338** |
| 🖥️ Telas | **38** |
| 🗄️ Tabelas no banco | **45**, com Row Level Security |
| 👥 Perfis de acesso | **5**, com permissões por módulo |

---

## Sobre mim

**Leonardo Aragão** · QA & Automation Specialist · Python · Playwright · React + Supabase · Maceió, AL — Brasil

Profissional de tecnologia focado em **Quality Assurance e automação**, transformando processos manuais em fluxos digitais confiáveis. Atuo com testes manuais, desenho de casos de teste, automação com Python e Playwright e desenvolvimento full stack com React e Supabase, para entregar produtos com qualidade de engenharia e velocidade de negócio.

**Neste projeto, fiz tudo de ponta a ponta:** o levantamento com a clínica, o desenho do produto, o desenvolvimento full stack, a segurança e a LGPD, os testes automatizados e a publicação. Também cuido da manutenção e da evolução do sistema em produção.

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-leoaragao.com-00FF99?style=flat-square&logo=googlechrome&logoColor=white)](https://www.leoaragao.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leonardo-arag%C3%A3o-a40346276/)
[![GitHub](https://img.shields.io/badge/GitHub-leoaragaov-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/leoaragaov)

**Outros projetos**

| Projeto | O que é |
|---|---|
| [artsy.finance](https://github.com/leoaragaov/artsy-portfolio) | ERP sob medida para indústria de decoração — **em produção** |
| [Atendente virtual no WhatsApp](https://github.com/leoaragaov/portfolio-atendente-whatsapp-ia) | Atendimento com IA e app da equipe para bar e restaurante — **em produção** |
| [SS Comercial](https://github.com/leoaragaov/sscomercial-portfolio) | Loja virtual e painel de gestão para loja de materiais de construção |
| [Portfólio de QA](https://github.com/leoaragaov/portfolio-qa-sistema-clinico) | Plano de testes manual e automatizado (pytest + Playwright) de um sistema de gestão clínica |
