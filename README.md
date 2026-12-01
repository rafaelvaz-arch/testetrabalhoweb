# 🐾 VetSystem A3

Sistema web em **PHP** e **MySQL** para gerenciamento de consultas de uma clínica veterinária, desenvolvido para o **Trabalho A3**.

## 🚀 Funcionalidades
* **Autenticação:** Login com sessões PHP (`$_SESSION`) e senhas criptografadas (`password_hash`).
* **Dashboard:** Indicadores de pets cadastrados, total de consultas e faturamento.
* **CRUD de Consultas:** Cadastro, listagem, edição e exclusão de atendimentos.
* **Busca Avançada:** Filtros combinados por nome do pet, status e data.
* **Relatório PDF:** Emissão de listagem consolidada em PDF (Dompdf).

## 🛠️ Tecnologias
* PHP 8+ (PDO)
* MySQL (`utf8mb4`)
* Bootstrap 5.3.3
* Dompdf

## ⚙️ Como Executar
1. Copie a pasta do projeto para o servidor web como `PROJETO-A3` (ex.: `htdocs/PROJETO-A3/`).
2. Execute o `script.sql` no MySQL para criar o banco `clinica_vet` e as 6 tabelas (`usuarios`, `especies`, `tutores`, `veterinarios`, `pets` e `consultas`).
3. Execute o `script2.sql` para criar o usuário do banco e o administrador padrão.
4. Confira os dados de conexão em `config/conexao.php` (porta padrão configurada: `3307`).
5. Acesse `http://localhost/PROJETO-A3/auth/login.php`.
