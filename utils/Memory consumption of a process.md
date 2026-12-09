##### Say the process is firefox

```bash
ps aux | grep -i '[f]irefox' | awk '{sum += $6} END {printf "Firefox total RAM: %.2f MB\n", sum/1024}'
```