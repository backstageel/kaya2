# Architecture and Product Scope

Last updated: 2025-08-28

## 1. Overview

This project aims to build a gatehouse/concierge management system ("Portaria") aligned with the HTML templates under `template/portaria`. The application supports day-to-day operations at residential or commercial condominiums, enabling porters to manage visitors, entries/exits, parcels, and incidents with proper traceability and access control.

The UI modules in the templates are:
- Dashboard
- Visitantes (Visitors)
- Entradas (Entries)
- Saídas (Exits)
- Correspondências (Mail/Parcels)
- Ocorrências (Incidents)
- Configurações (Settings)

## 2. Product Scope (MVP e Extensões)

O escopo inclui os fluxos operacionais da portaria e módulos adicionais solicitados:
- Gestão de Visitantes: cadastrar e pesquisar visitantes; captura de identificação básica.
- Entradas/Saídas (Check-in/Check-out): registrar entradas e saídas, vincular a visitas e atribuir crachás.
- Correspondências: registrar recebimento e entrega com comprovante.
- Ocorrências: registrar com tipo, severidade, notas e anexos.
- Dashboard: KPIs diários (entradas, saídas, visitas ativas, encomendas pendentes, ocorrências abertas).
- Autenticação e papéis: Admin, Porteiro, Morador/Residente.
- Gestão de Moradores: cadastro de moradores e unidades (dados de contato, dependentes/veículos opcionais).
- Financeiro do Condomínio: gestão de quotas/mensalidades/taxas, emissão e controle de pagamentos com automação via Referências Bancárias, M‑Pesa e outras carteiras eletrônicas.
- Reservas de Espaços Comuns: catálogo de espaços, regras, disponibilidade, solicitações e calendário.
- Manutenções: abertura, priorização, atribuição e acompanhamento de pedidos.
- Gestão de Documentos: publicação/armazenamento de regulamentos, atas e comunicados com controle de acesso.
- Portal do Morador: acesso do morador para gerir seus dados, visualizar/comprovar pagamentos, reservas, comunicados e histórico de visitas/correspondências.

Fora de escopo imediato (pode virar marcos futuros):
- Pré-cadastro de visitantes pelo morador via app antes da chegada.
- Integrações com hardware de controle de acesso (catracas, câmeras LPR).
- Multi-condomínio (multi-tenant) e faturamento avançado.
- Workflows/SLA avançados para ocorrências e manutenção.

## 3. Personas and Roles

- Porteiro (Porter): front-desk operator. Primary user recording entries/exits, parcels, and basic incidents.
- Administrador (Admin): configures settings, manages users/roles, views reports.
- Morador/Residente (Resident): receives notifications, can confirm parcel pickup and view personal visit history (future).

RBAC (high level):
- Admin: full access to settings and audit.
- Porteiro: create/read most operational records; limited update; cannot access system-level settings.
- Morador: read-only to personal data and confirmations.

## 4. Domain Terminology (Glossary)

The terminology is maintained in Portuguese (pt-BR) with English hints to align with the UI templates.

- Portaria (Gatehouse/Concierge):
  O posto de controle de acesso. No sistema, representa o contexto operacional onde entradas, saídas, correspondências e ocorrências são registradas.

- Visitante (Visitor):
  Pessoa que acessa o condomínio sem ser morador/funcionário. Dados básicos: nome completo, documento (RG/CPF ou passaporte), telefone, empresa (opcional), foto, status (ativo/bloqueado).

- Visita (Visit):
  O motivo e o contexto da presença do visitante. Relaciona-se a um anfitrião (morador/unidade) e pode ter agendamento. Campos típicos: finalidade, anfitrião, scheduled_at, checked_in_at, checked_out_at, crachá/passe, observações.

- Entrada (Entry / Check-in):
  Registro do momento em que a pessoa/veículo ingressa pelo acesso. A entrada referencia uma Visita, opcionalmente um veículo (placa), o porteiro responsável e o portão/guarita. Pode emitir/associar um crachá.

- Saída (Exit / Check-out):
  Registro do momento em que a pessoa/veículo deixa o local. Normalmente fecha o ciclo de uma Visita (checked_out_at).

- Correspondência (Mail/Parcel):
  Objetos recebidos na portaria destinados a moradores/unidades. Campos típicos: tipo (carta, encomenda, documento), transportadora, rastreio, destinatário (morador/unidade), received_at, delivered_at, comprovante (assinatura/foto), observações.

- Ocorrência (Incident):
  Evento relevante registrado na portaria (p. ex., incidente de segurança, perda de cartão, comportamento inadequado). Campos: tipo, severidade, descrição, anexos, reported_by, resolved_at, status.

- Crachá/Pass (Badge):
  Identificador físico/virtual entregue ao visitante durante a estadia. Pode ser numerado e reutilizado. Deve ser devolvido na saída.

- Unidade / Bloco (Unit / Building):
  Endereço interno do condomínio. Usado para associar visitantes, correspondências e ocorrências a um destinatário/locação.

- Anfitrião (Host/Resident):
  Morador/empresa que recebe o visitante.

- Agendamento (Scheduling):
  Reserva prévia de visita em data/horário, opcional para acelerar check-in.

- Protocolo (Receipt/Acknowledgement):
  Evidência de entrega (assinatura digital, foto) utilizada em Correspondências.

## 5. Core Entities (High-Level)

- User: roles (Admin, Porteiro, Morador), profile.
- Resident (Morador): user_id (opcional quando compartilhando credenciais), unit_id, contatos, status.
- Unit (Unidade): bloco, fração/apartamento, vagas (opcional), metadados.
- Visitor: name, document_id, phone, company, photo_path, status.
- Visit: visitor_id, host_id (resident/user/unit), purpose, scheduled_at, checked_in_at, checked_out_at, badge_id, notes.
- Entry: visit_id, occurred_at, porter_id, gate, vehicle_plate.
- Exit: visit_id, occurred_at, porter_id, gate.
- Correspondence: recipient_id (resident/unit), type, carrier, tracking, received_at, delivered_at, proof_path, notes, received_by (porter_id), delivered_by (porter_id).
- Occurrence: type, severity, description, status, attachments, reported_by, reported_at, resolved_at, related_unit_id or related_visit_id.
- FinancialCharge: unit_id, resident_id (opcional), competence_month, due_date, amount, description, status (open/paid/overdue), reference_code (para pagamento bancário), mpesa_ref (opcional).
- Payment: charge_id, method (bank_ref/mpesa/e-wallet/other), paid_at, amount, gateway_payload, reconciled_at.
- Amenity (Espaço Comum): nome, regras, capacidade, horários.
- Reservation: amenity_id, resident_id, unit_id, start_at, end_at, status (requested/approved/rejected/cancelled), notes.
- MaintenanceRequest: opened_by (user/resident), unit_id (opcional), type, priority, description, status, assigned_to, opened_at, closed_at.
- Document: title, category, file_path, published_at, expires_at (opcional), visibility (admin/porteiro/morador), version.
- Announcement/Notice (Comunicado): title, body, audience (global/bloco/unidade), published_at, expires_at (opcional), channels (in-app/email/sms/whatsapp).

Relationships (simplified):
- Visitor 1—n Visit; Visit 1—1 Entry (first check-in) and 0—1 Exit (checkout); Entry/Exit reference porter (User).
- Resident 1—n Correspondence; cada encomenda tem ciclo de recebido→entregue.
- Unit 1—n FinancialCharge; FinancialCharge 1—n Payment.
- Resident 1—n Reservation em Amenity; regras controlam conflitos e aprovações.
- Occurrence pode relacionar a uma Unit, uma Visit, ou ser geral.

## 6. Key Workflows (Happy Paths)

- Check-in (Entrada):
  1) Buscar/registrar Visitante → 2) Selecionar Anfitrião/Unidade → 3) Criar Visita → 4) Registrar Entrada (hora, porteiro, portão, placa opcional) → 5) Emitir Crachá.

- Check-out (Saída):
  1) Localizar Visita ativa → 2) Registrar Saída → 3) Devolver Crachá → 4) Encerrar Visita.

- Recebimento de Correspondência:
  1) Registrar item (tipo, transportadora, rastreio, destinatário) → 2) Guardar com etiqueta → 3) Notificar destinatário → 4) Entrega com Protocolo (foto/assinatura) → 5) Marcar delivered_at.

- Registro de Ocorrência:
  1) Informar tipo e severidade → 2) Descrever fatos e anexar evidências → 3) Associar a unidade/visita (se aplicável) → 4) Atualizar status até resolução.

- Financeiro (Pagamento de Quotas/Mensalidades):
  1) Gerar lançamentos por unidade (competência e vencimento) → 2) Emitir referência bancária/M‑Pesa → 3) Receber confirmação do pagamento → 4) Conciliar e emitir recibo → 5) Atualizar status do lançamento.

- Reservas de Espaços Comuns:
  1) Morador solicita reserva → 2) Validação de regras e conflitos → 3) Aprovação (automática ou por admin) → 4) Confirmação e notificação → 5) Registro no calendário.

- Manutenções:
  1) Abertura do pedido (morador/admin) → 2) Priorização e atribuição → 3) Execução e atualizações de status → 4) Encerramento com relatório/anexos.

- Documentos e Comunicados:
  1) Publicação pelo admin → 2) Definição de visibilidade → 3) Notificação aos públicos-alvo → 4) Acesso e downloads com controle de permissões.

## 7. Non-Functional Notes (Guidelines)

- Auditabilidade: manter trilha de auditoria para check-in/out, entrega de correspondências e alterações de ocorrências.
- Privacidade: dados pessoais de visitantes devem ser tratados conforme boas práticas (retenção mínima necessária, consentimento quando aplicável).
- Performance: listas paginadas e filtros; dashboards com agregações cacheadas.
- Internacionalização: texto base em pt-BR; possibilidade de i18n futura.

## 8. Assumptions & Open Questions

Assumptions:
- Um condomínio único por instalação (multi-tenant fora do MVP).
- Badge físico simples, sem integração com controle de acesso eletrônico no MVP.

Open Questions:
- Precisa de integração com e-mail/SMS/WhatsApp para notificações?
- Quais documentos são aceitos como identificação do visitante (varia por cliente)?
- Política de retenção de imagens/fotos e comprovantes.
