# Agente Sysfolha Sync — downloads

Canal oficial de distribuição do **Agente Sysfolha Sync**, o agente Windows que
replica um banco de folha de pagamento (SQL Server) para um banco espelho de
esquema idêntico.

Este repositório contém **apenas os instaladores**. O código-fonte é privado.

## Instalar

Baixe o `SysfolhaSync_Setup_vX.Y.Z.exe` mais recente em
[**Releases**](../../releases/latest) e execute.

- A instalação é **por usuário** (`%LOCALAPPDATA%\Programs\SysfolhaSync`) e **não
  pede permissão de administrador**.
- Sua configuração (`config.ini`) e o histórico de alterações (`logs\`) são
  preservados em toda atualização.

## Atualizações

A partir da versão 1.0.0 o agente **verifica sozinho** se há versão nova (uma vez
por dia) e avisa no painel e na bandeja. Ele **não instala nada sem você mandar**:
a atualização começa quando você clica em "Atualizar agora".

Para desligar a verificação, edite o `config.ini` ao lado do executável:

```ini
[update]
enabled = false
```

## Verificar o download

Cada release traz um `version.json` com o **SHA-256** do instalador. Para conferir:

```powershell
Get-FileHash .\SysfolhaSync_Setup_v1.0.0.exe -Algorithm SHA256
```

O valor precisa bater com o campo `sha256` do `version.json` daquele release.

## Suporte

Abra uma [issue](../../issues) descrevendo o problema e a versão instalada (ela
aparece no rodapé do painel).
