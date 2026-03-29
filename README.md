# RID - Sistema Web em PHP

Projeto funcional em PHP para a startup **RID (Registro Inteligente de Serviços)**.

## O que está implementado

- Cadastro e login de **cliente** e **mecânico**
- Perfil do usuário
- Cadastro de veículos pelo cliente
- Registro de serviços pelo mecânico
- Upload de **fotos** do serviço
- Participantes do serviço
- Histórico do veículo e consulta de serviços
- Dashboard com dados principais
- Área administrativa básica

## Stack

- PHP 8+
- JSON local (para funcionar rápido sem configuração extra)
- HTML + CSS + JavaScript básico

## Identidade visual usada

Como a fonte exata da RID não foi informada no pedido, foi adotada uma identidade visual consistente com:

- azul principal
- azul forte
- branco
- grafite escuro
- fonte **Poppins**

Se quiser trocar para a fonte oficial da RID, basta ajustar o arquivo `public/style.css`.

## Como executar

### Opção 1 - servidor embutido do PHP

No terminal, dentro da pasta do projeto, rode:

```bash
php -S localhost:8000 -t public
```

Depois abra:

```text
http://localhost:8000
```

### Opção 2 - XAMPP / Laragon / WAMP

- copie a pasta `rid_site` para o diretório do servidor
- aponte o DocumentRoot para a pasta `public`
- acesse pelo navegador

## Contas de demonstração

- Cliente: `cliente@rid.com` / `cliente123`
- Mecânico: `mecanico@rid.com` / `mecanico123`
- Admin: `admin@rid.com` / `admin123`

## Estrutura

```text
rid_site/
├── app/
│   ├── auth.php
│   ├── config.php
│   ├── db.php
│   └── helpers.php
├── public/
│   ├── index.php
│   └── style.css
├── storage/
│   └── uploads/
└── README.md
```

## Observações

- Os dados são criados automaticamente no primeiro acesso em `storage/data.json`.
- O sistema aceita apenas **imagens** no envio de mídia.
- Vídeos foram removidos conforme solicitado.
- Para produção, o ideal é migrar para **MySQL** e adicionar melhorias como CSRF, paginação, recuperação de senha e edição/exclusão completa de registros.
