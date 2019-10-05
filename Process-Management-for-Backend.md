## Process Management for backend 

## Start Process
> We use [pm2](http://pm2.keymetrics.io) to manage backend processes

```
PORT=8082 pm2 start 'bin/www/server.js' --name survey-backend --instances 8
```

1. `PORT=8082` is to specify port to listen incoming request,
2. `pm2` is a tool to manage node processes,
3. `start` is a command to create or start processes,
4. `bin/www/server.js` is path to application file,
5. `--name` is a name of the project or process,
6. `survey-backed` is name of an application,
7. `--instances` is number of processes to run

## Status Processes
> After we had started the process, we can restart it by using `--name`
```
pm2 status survey-backend
```

## Restart Processes
```
pm2 restart survey-backend
```

## Remove Processes
```
pm2 delete survey-backend
```