# Kibana-Query-Language
A cheatsheet for Kibana Query Language (KQL)
# Kibana Query Language (KQL) Cheatsheet

## Basic Syntax

### Simple Field Matching
```
field:value
status:active
http.status:200
```

### Multiple Conditions (AND)
```
status:active AND user:john
http.status:200 AND method:GET
```

### OR Operator
```
status:active OR status:inactive
method:GET OR method:POST
```

### NOT Operator
```
NOT status:inactive
NOT http.status:404
```

## String Queries

### Exact Match
```
message:"exact phrase"
status:"pending review"
```

### Wildcards
```
name:jo*
user:*admin*
path:/api/*/users
```

### Case Sensitivity
KQL is case-insensitive by default for field names and values.

## Numeric Operators

### Comparison Operators
```
http.status:>400
response.time:<100
bytes:>=1024
count:<=5
```

### Range Queries
```
timestamp:[2024-01-01 TO 2024-12-31]
bytes:[100 TO 1000]
response.time:[10 TO 50]
```

## Date/Time Queries

### Absolute Dates
```
timestamp:"2024-01-15"
timestamp:[2024-01-01 TO 2024-12-31]
```

### Relative Dates
```
timestamp:>now-1d
timestamp:>now-7d
timestamp:>now-1h
timestamp:>now-30m
```

## Field Existence

### Field Exists
```
field:*
user:*
```

### Field Does Not Exist
```
NOT field:*
NOT user:*
```

## Nested Objects

### Access Nested Fields
```
user.name:john
response.headers.content-type:"application/json"
metadata.tags:"production"
```

## Arrays

### Search in Array Fields
```
tags:security
tags:(security OR monitoring)
```

### Match Any Element
```
items:[>=5]
scores:[>85]
```

## Complex Queries

### Combining Conditions
```
(status:active OR status:pending) AND user:john
method:POST AND (http.status:200 OR http.status:201)
NOT (environment:test OR environment:dev) AND status:error
```

### Grouping with Parentheses
```
(department:sales OR department:marketing) AND region:EMEA
```

## Common Patterns

### HTTP Errors
```
http.status:[400 TO 599]
NOT http.status:[200 TO 299]
```

### Time-based Filters
```
@timestamp:>now-24h
timestamp:[now-7d TO now]
timestamp:>now-1h AND timestamp:<now
```

### Log Levels
```
level:(ERROR OR CRITICAL)
NOT level:DEBUG
log.level:WARN
```

### Environment Filtering
```
environment:production
NOT environment:(test OR development)
```

### User Activity
```
user.id:* AND action:login
username:admin AND NOT action:logout
```

## Tips and Best Practices

- **Field names are case-insensitive** but values may be case-sensitive depending on your mapping
- **Use quotes** around values with spaces or special characters
- **Wildcards** (*) work at the beginning, middle, or end of values
- **NOT operator** must have a space after it
- **AND has higher precedence** than OR, use parentheses for clarity
- **Empty results?** Check if the field exists in your data with `field:*`
- **Performance:** More specific queries run faster; avoid broad wildcards when possible
- **Boolean operators** (AND, OR, NOT) must be uppercase

## Special Characters

If your value contains special characters, wrap it in quotes:
```
message:"error: connection failed"
path:"/api/v1/users"
email:"user@example.com"
```
