# tenant:install:pending

Instala os tenants com `tenancies.installation_status = "pending"` no banco de registro (master `tenancies`/`servers`).

## Disparo

- **Canônico:** entrada central em `cron_jobs` (`tenant:install:pending --limit=3`), executada por `app:cron:run` a cada minuto.
- Não existe provider do Symfony Scheduler para este comando. O antigo `TenantInstallScheduleProvider` (`#[AsSchedule('tenant-install')]`) foi removido em api-community#535 porque nenhum `messenger:consume scheduler_tenant-install` roda em produção e o disparo duplicava o `cron_jobs`.

## Permissões da credencial do registro

| Privilégio | Tabelas | Obrigatório | Uso |
| --- | --- | --- | --- |
| `SELECT` | `tenancies`, `servers`, `information_schema` | sim | ler a fila e checar colunas |
| `UPDATE` | `tenancies` | sim | `claimTenant` e `installation_status` (`installing`/`installed`/`failed`) |
| `ALTER` | `tenancies`, `servers` | não | autocorreção das colunas `installation_status` e do monitor (`monitored`, `monitor_frequency`, `monitor_type`, `health_uri`) |

Grant mínimo recomendado (substitua usuário/host/banco):

```sql
GRANT SELECT, UPDATE ON `<registro>`.`tenancies` TO '<usuario-da-app>'@'<host>';
GRANT SELECT ON `<registro>`.`servers` TO '<usuario-da-app>'@'<host>';
```

## Degradação segura (api-community#535)

- `ALTER` negado (MySQL 1044/1142/1143/1227): o comando registra `warning` com o SQL exato a aplicar com um usuário privilegiado e **segue** para a instalação.
- `installation_status` ausente e `ALTER` negado: não há fila a ler; o comando avisa e termina com sucesso para não travar o cron central.
- `--ensure-schema-only` retorna falha (`schema incomplete`) quando alguma coluna não pôde ser criada, para uso em checagens de deploy.
- `UPDATE` negado: não dá para instalar nenhum tenant; o comando registra **um** `error` acionável (`registry user lacks UPDATE`) e termina com falha, sem stack trace por tenant.
- Outros erros de banco não são engolidos.
