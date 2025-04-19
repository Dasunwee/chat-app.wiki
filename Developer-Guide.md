## API Reference

### WebSocket Events
| Event | Direction | Data Format |
|-------|-----------|-------------|
| `message` | Client→Server | `{text: string}` |
| `typing` | Server→Client | `{userId: string}` |

### REST Endpoints
`GET /health`
```json
{
  "status": "ok",
  "version": "1.0.0"
}
```

## Testing
```bash
npm test
# Coverage report: coverage/lcov-report/index.html
```