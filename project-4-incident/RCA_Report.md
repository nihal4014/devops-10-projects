# Production Incident Root Cause Analysis (RCA)
- **Incident**: 502 Bad Gateway / Pod CrashLoopBackOff
- **Root Cause**: High Memory Consumption (OOMKilled) in Web Container
- **Fix Applied**: Adjusted resource requests to 250mi and limits to 500mi in Deployment manifest.
- **Prevention**: Configured Horizontal Pod Autoscaler (HPA) and alert thresholds.
