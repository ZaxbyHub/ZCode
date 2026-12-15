# escape=`
FROM mcr.microsoft.com/windows/servercore:ltsc2022@sha256:0b20e2a69f6596cccca3921b52c6d7c3590fe462885b33c9b2e65f5205357764
SHELL ["powershell", "-NoLogo", "-NoProfile", "-Command", "$ErrorActionPreference='Stop'; $ProgressPreference='SilentlyContinue';"]
ENV NODE_URL=https://nodejs.org/dist/v24.24.0/node-v24.24.0-win-x64.zip `
    NODE_SHA256=97cde0e6f2bfc44422cdb37ea507ca06f257b8bd70852ee532d44684e46561fc `
    MINGIT_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-busybox-64-bit.zip `
    MINGIT_SHA256=baa40c1b8d5897826f47c2b819156553b89833bc52cb42cdfca7d1f0faeed34a `
    PNPM_HOME=C:\pnpm npm_config_cache=C:\npm-cache
RUN New-Item -ItemType Directory -Force C:\Tools,C:\src,C:\pnpm,C:\npm-cache | Out-Null; `
    Invoke-WebRequest -UseBasicParsing $env:NODE_URL -OutFile C:\Tools\node.zip; `
    if ((Get-FileHash C:\Tools\node.zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne $env:NODE_SHA256) { throw 'Node digest mismatch' }; `
    Expand-Archive C:\Tools\node.zip C:\Tools\node-dist; Move-Item C:\Tools\node-dist\node-v24.24.0-win-x64 C:\Tools\node; `
    Invoke-WebRequest -UseBasicParsing $env:MINGIT_URL -OutFile C:\Tools\mingit.zip; `
    if ((Get-FileHash C:\Tools\mingit.zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne $env:MINGIT_SHA256) { throw 'MinGit digest mismatch' }; `
    Expand-Archive C:\Tools\mingit.zip C:\Tools\MinGit; Remove-Item C:\Tools\node.zip,C:\Tools\mingit.zip
RUN $containerPath = 'C:\pnpm;C:\Tools\node;C:\Tools\MinGit\cmd;C:\Tools\MinGit\usr\bin;' + $env:PATH; setx /M PATH $containerPath | Out-Null; `
    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
RUN corepack enable; corepack prepare pnpm@10.33.2 --activate; node --version; pnpm --version
WORKDIR C:\src
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc ./
COPY . .
RUN pnpm install --frozen-lockfile --ignore-scripts; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    C:\Tools\node\npm.cmd rebuild @electron-internal/extract-zip --prefix .; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    C:\Tools\node\node.exe node_modules\electron\install.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    icacls C:\src /grant '*S-1-5-93-2-2:(OI)(CI)M' /T /C | Out-Null; `
    icacls C:\pnpm /grant '*S-1-5-93-2-2:(OI)(CI)M' /T /C | Out-Null; `
    icacls C:\npm-cache /grant '*S-1-5-93-2-2:(OI)(CI)M' /T /C | Out-Null
USER ContainerUser
CMD ["C:\\Tools\\node\\pnpm.cmd", "run", "test:engineering"]
