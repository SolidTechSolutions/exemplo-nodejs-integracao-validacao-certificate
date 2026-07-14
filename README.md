# 🇧🇷 SolidSign API - Exemplo de Validação de Certificado (X.509)

Este projeto demonstra a integração com a **SolidSign API** para validar certificados digitais X.509 (`.cer`, `.crt`, `.pem`, `.der`), retornando um relatório de validade detalhado. Suporta dois modos: **batch** (lê arquivos de uma pasta local) e **form** (recebe arquivos via upload HTTP). Usa `fetch` + `FormData` nativos (Node.js 18+).

> **Nota:** diferentemente dos endpoints de assinatura, a resposta usa a chave **`certificateValidations`** (e não `documentValidations`).

## Estrutura do Projeto

* **src/index.js:** Servidor Fastify que expõe os endpoints `/batch` e `/form` (uploads via `@fastify/multipart`).
* **src/service.js:** Funções `validateBatch` / `validateForm` que orquestram `POST /solidsign/dsig/validation/verify-certificate` com `fetch` + `FormData` nativos.

## Configuração (.env)

| Atributo | Descrição | Exemplo / Valor |
| :--- | :--- | :--- |
| `SOLIDSIGN_BASE_URL` | URL base da SolidSign API (sem o caminho). | `https://solidsign.com.br` |
| `SOLIDSIGN_AUTHORIZATION` | Token JWT de autorização (Bearer). | `Bearer eyJhbGciOiJIUzI1...` |
| `SOLIDSIGN_BATCH_INPUT_PATH` | Pasta local com os certificados a validar (modo batch). | `C:/certificates` |
| `SOLIDSIGN_BATCH_OUTPUT_PATH` | Pasta onde o relatório JSON de validação será salvo. | `C:/validation_results` |

## Endpoints

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/certificate/validate/batch` | Valida todos os `.cer/.crt/.pem/.der` da pasta de entrada e salva o relatório JSON. |
| `POST` | `/api/certificate/validate/form` | Valida certificados enviados como `multipart/form-data` (campos `document`, `authorization`, `baseUrl`). |

## Stack
1. Node.js 18+
2. Fastify + @fastify/multipart
3. fetch + FormData + Blob (nativos, sem axios)
4. dotenv

## Como Executar

1. **Configurar:** `cp .env.example .env` e ajuste as variáveis.
2. **Instalar:** `npm install`
3. **Iniciar:** `npm start`
4. **Testar (batch):** `curl -X POST http://localhost:3197/api/certificate/validate/batch`
5. **Testar (form):** `curl -X POST http://localhost:3197/api/certificate/validate/form -F "document=@/caminho/certificado.cer" -F "authorization=Bearer eyJ..." -F "baseUrl=https://solidsign.com.br"`

## Resposta

O relatório contém `documentCount` e a lista **`certificateValidations[]`**. Cada certificado traz `certificateStatus`, `commonName`, `subjectName`, `issuerName`, `notBefore`/`notAfter`, algoritmo de criptografia e a validação da cadeia/revogação.

## Tratamento de Erros
O serviço verifica `resp.ok` e registra o status e o corpo detalhado no console. Este é o endpoint mais simples de testar, pois aceita qualquer certificado X.509 (não exige documento assinado).

---

# 🇬🇧 SolidSign API - Certificate Validation Example (X.509)

This project demonstrates the integration with the **SolidSign API** to validate X.509 digital certificates (`.cer`, `.crt`, `.pem`, `.der`), returning a detailed validity report. It supports two modes: **batch** (reads files from a local folder) and **form** (receives files via HTTP upload). Uses native `fetch` + `FormData` (Node.js 18+).

> **Note:** unlike the signature endpoints, the response uses the **`certificateValidations`** key (not `documentValidations`).

## Project Structure

* **src/index.js:** Fastify server exposing the `/batch` and `/form` endpoints (uploads via `@fastify/multipart`).
* **src/service.js:** `validateBatch` / `validateForm` functions orchestrating `POST /solidsign/dsig/validation/verify-certificate` with native `fetch` + `FormData`.

## Configuration (.env)

| Attribute | Description | Example / Value |
| :--- | :--- | :--- |
| `SOLIDSIGN_BASE_URL` | Base URL of the SolidSign API (without path). | `https://solidsign.com.br` |
| `SOLIDSIGN_AUTHORIZATION` | Authorization JWT Token (Bearer). | `Bearer eyJhbGciOiJIUzI1...` |
| `SOLIDSIGN_BATCH_INPUT_PATH` | Local folder with certificates to validate (batch mode). | `C:/certificates` |
| `SOLIDSIGN_BATCH_OUTPUT_PATH` | Local folder where the JSON validation report will be saved. | `C:/validation_results` |

## Endpoints

| Method | Route | Description |
| :--- | :--- | :--- |
| `POST` | `/api/certificate/validate/batch` | Validates all `.cer/.crt/.pem/.der` files in the input folder and saves the JSON report. |
| `POST` | `/api/certificate/validate/form` | Validates certificates sent as `multipart/form-data` (fields `document`, `authorization`, `baseUrl`). |

## Stack
1. Node.js 18+
2. Fastify + @fastify/multipart
3. fetch + FormData + Blob (native, no axios)
4. dotenv

## How to Run

1. **Configure:** `cp .env.example .env` and set the variables.
2. **Install:** `npm install`
3. **Start:** `npm start`
4. **Test (batch):** `curl -X POST http://localhost:3197/api/certificate/validate/batch`
5. **Test (form):** `curl -X POST http://localhost:3197/api/certificate/validate/form -F "document=@/path/certificate.cer" -F "authorization=Bearer eyJ..." -F "baseUrl=https://solidsign.com.br"`

## Response

The report contains `documentCount` and the **`certificateValidations[]`** list. Each certificate carries `certificateStatus`, `commonName`, `subjectName`, `issuerName`, `notBefore`/`notAfter`, encryption algorithm, and the chain/revocation validation.

## Error Handling
The service checks `resp.ok` and logs the status and detailed body to the console. This is the easiest endpoint to test, as it accepts any X.509 certificate (no signed document required).

---

# 🇪🇸 SolidSign API - Ejemplo de Validación de Certificado (X.509)

Este proyecto demuestra la integración con la **SolidSign API** para validar certificados digitales X.509 (`.cer`, `.crt`, `.pem`, `.der`), devolviendo un informe de validez detallado. Admite dos modos: **batch** (lee archivos de una carpeta local) y **form** (recibe archivos vía carga HTTP). Usa `fetch` + `FormData` nativos (Node.js 18+).

> **Nota:** a diferencia de los endpoints de firma, la respuesta usa la clave **`certificateValidations`** (no `documentValidations`).

## Estructura del Proyecto

* **src/index.js:** Servidor Fastify que expone los endpoints `/batch` y `/form` (cargas vía `@fastify/multipart`).
* **src/service.js:** Funciones `validateBatch` / `validateForm` que orquestan `POST /solidsign/dsig/validation/verify-certificate` con `fetch` + `FormData` nativos.

## Configuración (.env)

| Atributo | Descripción | Ejemplo / Valor |
| :--- | :--- | :--- |
| `SOLIDSIGN_BASE_URL` | URL base de la SolidSign API (sin la ruta). | `https://solidsign.com.br` |
| `SOLIDSIGN_AUTHORIZATION` | Token JWT de autorización (Bearer). | `Bearer eyJhbGciOiJIUzI1...` |
| `SOLIDSIGN_BATCH_INPUT_PATH` | Carpeta local con los certificados a validar (modo batch). | `C:/certificates` |
| `SOLIDSIGN_BATCH_OUTPUT_PATH` | Carpeta donde se guardará el informe JSON de validación. | `C:/validation_results` |

## Endpoints

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/certificate/validate/batch` | Valida todos los `.cer/.crt/.pem/.der` de la carpeta de entrada y guarda el informe JSON. |
| `POST` | `/api/certificate/validate/form` | Valida certificados enviados como `multipart/form-data` (campos `document`, `authorization`, `baseUrl`). |

## Stack
1. Node.js 18+
2. Fastify + @fastify/multipart
3. fetch + FormData + Blob (nativos, sin axios)
4. dotenv

## Cómo Ejecutar

1. **Configurar:** `cp .env.example .env` y ajuste las variables.
2. **Instalar:** `npm install`
3. **Iniciar:** `npm start`
4. **Probar (batch):** `curl -X POST http://localhost:3197/api/certificate/validate/batch`
5. **Probar (form):** `curl -X POST http://localhost:3197/api/certificate/validate/form -F "document=@/ruta/certificado.cer" -F "authorization=Bearer eyJ..." -F "baseUrl=https://solidsign.com.br"`

## Respuesta

El informe contiene `documentCount` y la lista **`certificateValidations[]`**. Cada certificado trae `certificateStatus`, `commonName`, `subjectName`, `issuerName`, `notBefore`/`notAfter`, algoritmo de cifrado y la validación de la cadena/revocación.

## Gestión de Errores
El servicio verifica `resp.ok` y registra el estado y el cuerpo detallado en la consola. Este es el endpoint más simple de probar, ya que acepta cualquier certificado X.509 (no requiere documento firmado).
