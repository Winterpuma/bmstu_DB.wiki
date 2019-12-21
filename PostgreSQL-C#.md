Подружим PostgreSQL с C#.   
Для этого используем [npgsql](https://www.npgsql.org/doc/index.html).  
Нужно добавить ссылку на пакет nuget в проект. 
* [Можно так](https://www.nuget.org/packages/Npgsql/)
* Или в VisualStudio в открытом проекте в обозревателе решений: ссылки -> управление пакетами nuget -> ищем npgsql.   

Дальше можно копировать примеры из документации microsoft:
### [Хорошие примеры Microsoft](https://docs.microsoft.com/ru-ru/azure/postgresql/connect-csharp)  
### [Примеры Sqlines](http://www.sqlines.com/postgresql/npgsql_cs_result_sets)  
### [Npgsql Basic Usage](http://www.npgsql.org/doc/basic-usage.html#stored-functions-and-procedures)

## Подводные камни:   
Для **хранимой функции** (созданной через CREATE FUNCTION, а не CREATE PROCEDURE) можно использовать CommandType.StoredProcedure, но это не даст преимущества перед вызовом вручную(SELECT * FROM function_name).

Для **хранимой процедуры**(CREATE PROCEDURE) же, не нужно использовать CommandType.StoredProcedure, а просто вызвать CALL procedure_name.

```sql
// For functions
using (var cmd = new NpgsqlCommand("SELECT my_func(1, 2)", conn))
using (var reader = cmd.ExecuteReader()) { ... }

// For procedures
using (var cmd = new NpgsqlCommand("CALL my_proc(1, 2)", conn))
using (var reader = cmd.ExecuteReader()) { ... }
```
