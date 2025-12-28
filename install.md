1. first open termal of the folder and open the folder in the vscode.
2. npm init --yes 

3. install pakagaes >> npm i express nodemon 

# dev dependency ( most important )
4. npm install -D typescript ts-node nodemon @types/node @types/express


# Initialize TypeScript

5. npx tsc --init 

# a file is created in the root directory and paste this code into it.

{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "moduleResolution": "node",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true
  }
}


# strcture of project 

src/index.ts
pakage.json
tsconfig.json


#  update script in pakage.json

"scripts": {
  "dev": "ts-node-dev --respawn --transpile-only src/index.ts",
  "build": "tsc",
  "start": "node dist/index.js"
}

# or when you use nodemon use this.

make sure you update this tsconfig file.

{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "rootDir": "./src",
    "outDir": "./dist",
    "moduleResolution": "node",
    "esModuleInterop": true,
    "strict": true,
    "skipLibCheck": true
  }
}


# nodemon.json

{
  "watch": ["src"],
  "ext": "ts",
  "ignore": ["dist"],
  "exec": "ts-node src/index.ts"
}


# script in pakage.json

"scripts": {
  "dev": "nodemon",
  "build": "tsc",
  "start": "node dist/index.js"
}



