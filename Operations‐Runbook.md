## Monitoring
- **Railway Dashboard**: CPU/Memory usage
- **Custom Metrics**: `GET /health` response time

## Troubleshooting

### Common Issues
1. **Database Connection Failed**
   ```bash
   mongosh "mongodb_uri" --eval "db.runCommand({ping: 1})"
   ```
2. **Socket.IO Disconnects**
   ```javascript
   // Increase timeout
   new Server(server, {
     pingTimeout: 60000
   });
   ```