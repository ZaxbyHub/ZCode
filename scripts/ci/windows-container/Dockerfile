# escape=`
FROM mcr.microsoft.com/windows/servercore:ltsc2022@sha256:0b20e2a69f6596cccca3921b52c6d7c3590fe462885b33c9b2e65f5205357764
SHELL ["powershell", "-NoLogo", "-NoProfile", "-Command", "$ErrorActionPreference='Stop'; $ProgressPreference='SilentlyContinue';"]
ENV NODE_URL=https://nodejs.org/dist/v24.24.0/node-v24.24.0-win-x64.zip `
    NODE_SHA256=97cde0e6f2bfc44422cdb37ea507ca06f257b8bd70852ee532d44684e46561fc `
    MINGIT_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip `
    MINGIT_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd `
    PNPM_HOME=C:\pnpm npm_config_cache=C:\npm-cache
RUN New-Item -ItemType Directory -Force C:\Tools,C:\src,C:\pnpm,C:\npm-cache | Out-Null; `
    Invoke-WebRequest -UseBasicParsing $env:NODE_URL -OutFile C:\Tools\node.zip; `
    if ((Get-FileHash C:\Tools\node.zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne $env:NODE_SHA256) { throw 'Node digest mismatch' }; `
    Expand-Archive C:\Tools\node.zip C:\Tools\node-dist; Move-Item C:\Tools\node-dist\node-v24.24.0-win-x64 C:\Tools\node; `
    Invoke-WebRequest -UseBasicParsing $env:MINGIT_URL -OutFile C:\Tools\mingit.zip; `
    if ((Get-FileHash C:\Tools\mingit.zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne $env:MINGIT_SHA256) { throw 'MinGit digest mismatch' }; `
    Expand-Archive C:\Tools\mingit.zip C:\Tools\MinGit; Remove-Item C:\Tools\node.zip,C:\Tools\mingit.zip
RUN $containerPath = 'C:\pnpm;C:\Tools\node;C:\Tools\cmake\bin;C:\Tools\MinGit\cmd;C:\Tools\MinGit\usr\bin;' + $env:PATH; setx /M PATH $containerPath | Out-Null; `
    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
# VS 17.14.47 Build Tools + CMake 4.1.3 (both digest-pinned): the engineering
# suite compiles the Windows entry shim (CMake + C) and NSIS artifacts.
ENV VS_BUILDTOOLS_URL=https://download.visualstudio.microsoft.com/download/pr/818333a1-5ddd-4c7f-90ab-8c5c9d9fe944/83fd908a87523ed6430a7ab69473ff075ee55f04b69d7c6ee0cee1b9a30aa2f0/vs_BuildTools.exe `
    VS_BUILDTOOLS_SHA256=83fd908a87523ed6430a7ab69473ff075ee55f04b69d7c6ee0cee1b9a30aa2f0 `
    CMAKE_URL=https://github.com/Kitware/CMake/releases/download/v4.1.3/cmake-4.1.3-windows-x86_64.zip `
    CMAKE_SHA256=010d496453fdc5d11f88dbbcc0a5e54c5db7d9e04e008f516087d9d163301d89
RUN Invoke-WebRequest -UseBasicParsing $env:VS_BUILDTOOLS_URL -OutFile C:\Tools\vs_buildtools.exe; `
    if ((Get-FileHash C:\Tools\vs_buildtools.exe -Algorithm SHA256).Hash.ToLowerInvariant() -ne $env:VS_BUILDTOOLS_SHA256) { throw 'VS Build Tools digest mismatch' }; `
    $p = Start-Process -FilePath C:\Tools\vs_buildtools.exe -ArgumentList '--quiet','--wait','--norestart','--add','Microsoft.VisualStudio.Workload.VCTools','--includeRecommended' -Wait -PassThru; `
    if ($p.ExitCode -ne 0) { throw "VS Build Tools install failed: $($p.ExitCode)" }; `
    Remove-Item -LiteralPath C:\Tools\vs_buildtools.exe -Force; `
    Invoke-WebRequest -UseBasicParsing $env:CMAKE_URL -OutFile C:\Tools\cmake.zip; `
    if ((Get-FileHash C:\Tools\cmake.zip -Algorithm SHA256).Hash.ToLowerInvariant() -ne $env:CMAKE_SHA256) { throw 'CMake digest mismatch' }; `
    Expand-Archive C:\Tools\cmake.zip C:\Tools\cmake-dist; Move-Item C:\Tools\cmake-dist\cmake-4.1.3-windows-x86_64 C:\Tools\cmake; Remove-Item -LiteralPath C:\Tools\cmake.zip -Force; `
    $cl = Get-ChildItem 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\*\bin\Hostx64\x64\cl.exe' | Select-Object -First 1; `
    if (-not $cl) { throw 'cl.exe missing after VS install' }; `
    C:\Tools\cmake\bin\cmake.exe --version; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
RUN corepack enable; corepack prepare pnpm@10.33.2 --activate; node --version; pnpm --version
WORKDIR C:\src
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc ./
COPY . .
RUN pnpm config set package-import-method copy --global; pnpm install --frozen-lockfile --ignore-scripts; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    C:\Tools\node\npm.cmd rebuild @electron-internal/extract-zip --prefix .; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    C:\Tools\node\node.exe node_modules\electron\install.js; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    pnpm run build:bootstrap; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    pnpm --filter "@zcode/contracts" run build; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    pnpm --filter "@zcode/adapters" run build; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }; `
    icacls C:\src /grant '*S-1-5-93-2-2:(OI)(CI)M' /T /C | Out-Null; `
    icacls C:\pnpm /grant '*S-1-5-93-2-2:(OI)(CI)M' /T /C | Out-Null; `
    icacls C:\npm-cache /grant '*S-1-5-93-2-2:(OI)(CI)M' /T /C | Out-Null; `
    git config --system --add safe.directory C:/src; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
USER ContainerUser
CMD ["C:\\Tools\\node\\pnpm.cmd", "run", "test:engineering"]
