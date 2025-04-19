## CI/CD Pipeline

```mermaid
sequenceDiagram
    GitHub->>Railway: Push to main triggers deploy
    Railway->>MongoDB: Provisions database
```

### Environment Variables
| Variable | Required | Example |
|----------|----------|---------|
| `MONGODB_URI` | Yes | `mongodb+srv://...` |
| `PORT` | No | `4000` |

### Manual Deployment
```bash
railway up --detach
```