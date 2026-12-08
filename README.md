# Wavecast
Wavecast is web music streaming service developed as a project for learning react and web development.

# Tech stack
### frontend:
- JSX in modular style
- React UI
- React router DOM 7
- Vite 8 dev server/building tool
- Oxlint linting
- Plain css styling ```wavecast/src/styles```
- Native HTML 5 audio tag for playback

### backend:
- Node.js 22 runtime
- Native nodejs http module
- SQLite file-based database
- Session tokens TTL
- Password hashing auth
- Files are saved in ```backend/public/```, served by the same server
- REST API style

Building is implemented using docker.

# Starting dev server
## Dependencies
- Nodejs >= 22.13
- npm
- writeable database stored in ```/db/data.db```

## Fresh setup
```
cd wavecast
npm ci
```

## Running
### 2 terminal instances
```
# instace 1
cd backend
npm start
```

```
# instance 2
cd wavecast
npm run dev
```

### 1 instance
```
cd backend
npm start &
cd ../wavecast
npm run dev
# NOTE: you have to manually kill backend running proccess to shut everything down
```

# Building and running
The whole thing is just 2 docker commands:
```
sudo docker build -t wavecast . # building
sudo docker run -p 10000:10000 wavecast # running
```

# Lab reference
- [lab-1](./archieve/lab-1/lab-1.pdf)
- [lab-2](./archieve/lab-2/README.md)
- [lab-3](./archieve/lab-3/README.md)
- [lab-4](./archieve/lab-4/README.md)
- [lab-5](./archieve/lab-5/README.md)
- [lab-6](./archieve/lab-6/README.md)

