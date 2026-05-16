Path:
```
hospital/ui/
```

Framework:
- Vite + React
- Tailwind CSS
- Radix UI / ShadCN

The Hospital UI runs via Docker and is exposed at:
```
http://localhost:3000
```

---

## Docker build
Defined in:
```
hospital/ui/Dockerfile
```

---

## Notes
- Normally started via the main startup script.
- Can be disabled using `--no-hospital-ui`.