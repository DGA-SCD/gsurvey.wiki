## Process Management for Frontend 

## Start Process
> We use [pm2](http://pm2.keymetrics.io) to manage backend processes

```
PORT=8080 pm2 start server.js --name survey-app --instances 4
```

1. `PORT=8080` is to specify port to listen incoming request,
2. `pm2` is a tool to manage node processes,
3. `start` is a command to create or start processes,
4. `server.js` is path to application file,
5. `--name` is a name of the project or process,
6. `survey-frontend` is name of an application,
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