# Pendência: backup do banco na VPS

> Registrado em 24/11/2026, durante uma auditoria da VPS (`srv2182811`, IP 179.197.77.52).
> O objetivo deste projeto vai mudar. **Antes de alterar o projeto, faça o backup das inscrições já gravadas.**

## Situação encontrada

- O banco de produção fica em `/var/lib/formulario/inscricoes.db` (WAL ativo: `-wal` e `-shm` ao lado).
  - Ele fica **fora** de `/var/www/formulario`, então o deploy do GitHub Actions não o apaga.
  - Tamanho: 53 KB. Última gravação em 21/11/2026.
- O `db/backup.js` existe, mas **nunca foi agendado**: nem o root nem o `deploy` têm crontab.
  - A pasta de destino (`/var/backups/formulario`) provavelmente não existe.
  - O comentário do script cita `PUBLICACAO_HOSTINGER.md`, mas esse arquivo não existe no projeto.
- A permissão dos arquivos do banco é `644`, então qualquer usuário da VPS consegue lê-los.
- Não há backup nem snapshot da VPS no painel da Hostinger.

## O que fazer (como usuário `deploy` na VPS)

```bash
# 1. Pasta de backup e permissões
sudo mkdir -p /var/backups/formulario
sudo chown deploy:deploy /var/backups/formulario
chmod 700 /var/backups/formulario /var/lib/formulario

# 2. Backup manual (fazer ANTES de mudar o objetivo do projeto)
cd /var/www/formulario && node --env-file=.env db/backup.js
ls -la /var/backups/formulario

# 3. Agendar backup diário às 03:00 (horário da VPS, -03)
(crontab -l 2>/dev/null; echo '0 3 * * * cd /var/www/formulario && /usr/bin/node --env-file=.env db/backup.js >> /home/deploy/backup-formulario.log 2>&1') | crontab -
crontab -l
```

## Cópia fora da VPS

As cópias acima ficam no mesmo disco da VPS. Para guardar uma cópia fora dela, rode no PC:

```powershell
scp deploy@179.197.77.52:/var/backups/formulario/*.db .
```

Outra opção é criar um snapshot da VPS pelo hPanel ou pela API da Hostinger.

## Ao mudar o objetivo do projeto

- Decidir se as inscrições atuais (Semana Acadêmica) serão arquivadas ou migradas antes de alterar `db/schema.sql`.
- Se o schema mudar, manter a cópia do `.db` antigo junto com o `schema.sql` antigo, para conseguir ler os dados depois.
- Atualizar o `backup.js` caso o caminho ou o nome do banco mudem (`DB_PATH` / `BACKUP_DIR` no `.env`).
