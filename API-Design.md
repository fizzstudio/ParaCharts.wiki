## Risks

### `changeManifest`

The API `changeManifest` command allows a user to change the JSON manifest for loading data into the chart, which can be risky. Therefore, `changeManifest`, and the related manifest-loading code, must be hardened against risk.

From ChatGPT 5.1:

Is allowing file loading in the API risky?


Short answer: **Yes — *much* riskier than ParaActions itself.**
Long answer: **It depends on what the “JSON manifest” can express, where it is loaded, and who controls it.**

Below is a clean, structured breakdown of the risks, using the same threat-modeling lens as before.

---

#### ✅ **1. What is a “JSON manifest for loading data”?**

Typically such a manifest might define:

* dataset URLs
* schema information
* series definitions
* chart configuration
* maybe transformations (“derive this column”, “filter rows”, etc.)

If this is *all* it does, and if the host treats it purely as **data**, then it is safe.

But if the manifest influences **logic**, **loading behavior**, or **evaluation**, the risk can grow dramatically.

---

#### 🚨 **2. The security risk depends on three questions**

###### **(A) Does the manifest let user-controlled content specify *where* the data comes from?**

Example:

```json
{
  "datasets": [
    { "url": "https://evil.com/malware.json" }
  ]
}
```

If yes → potentially dangerous.

###### Why?

* **SSRF** (server-side request forgery) if loaded by your backend
* **Phishing / session probing**
* **Loading massive files → denial of service**
* **Tracking beacons / browser fingerprinting**
* **Pulling data from internal or private endpoints (10.0.x.x)**
* **Exfiltration of credentials via cookies or auth headers** (depending on CORS + fetch mode)

If chart data loading happens **client-side**, risk is lower.
If it happens **server-side**, risk is high.

---

###### **(B) Can the manifest reference *local* or *dynamic* files via scheme handlers?**

Dangerous examples:

```
file:///etc/passwd  
chrome://version  
blob:  
data:  
javascript:
```

If not sanitized → could leak or inject content.

---

###### **(C) Does the manifest describe *transformations*, not just data paths?**

This is where things get dangerous fast.

Safe:

```json
"transform": { "type": "filter", "column": "year", "value": "> 2020" }
```

Risky:

```json
"transform": "sum(columnA) + sqrt(userControlledValue)"
```

Very risky:

```json
"transform": "eval(userInput)"
```

Any of these effectively introduce **computation**, not configuration.

---

#### ⚠️ **3. The big distinction: “Data configuration” vs. “Computation configuration”**

ParaActions is safe because it is:

* finite
* whitelisted
* non-computational
* purely local
* cannot allocate new data
* cannot fetch or transform anything

But a JSON manifest that modifies **where data is fetched**, or **how it is transformed**, or **what code runs** can become:

* a data exfiltration vector
* a remote execution vector
* a denial-of-service vector
* a cross-origin/cross-site vector

So the question becomes:

> “Does the manifest simply *describe data*, or does it *cause actions*?”

If it causes actions, that’s a red flag.

---

#### 🔥 **4. Concrete Risks If Users Control the Data Manifest**

##### **Risk 1 — Fetching hostile or enormous files**

```
"dataUrl": "https://evil.com/2GB-file"
```

Results:

* app freeze
* memory exhaustion
* massive bandwidth consumption
* risk amplified if done server-side

---

##### **Risk 2 — Loading scripts disguised as data**

If you do:

```ts
fetch(url).then(res => res.json())
```

And the server returns:

```
while(true) {}
```

or

```
<script>alert('XSS')</script>
```

or

```
"__proto__": { "polluted": true }
```

You might crash or compromise the app if parsing isn’t hardened.

---

##### **Risk 3 — URL-based XSS / injection**

Data returned from remote endpoints might contain:

* HTML
* JS
* SVG
* malicious JSON structures

You must ensure *all* such data is treated as inert, not inserted into DOM without escaping.

---

##### **Risk 4 — SSRF if manifests are processed server-side**

A malicious user could point you to:

```
http://127.0.0.1:5432/internal-db
http://metadata.google.internal/...  
http://aws-internal/role-credentials  
```

Causing your own backend to leak privileged info.

---

##### **Risk 5 — Manipulating chart schema to break assumptions**

If the host expects:

```
{ columns: ["date", "value"] }
```

But the manifest says:

```
{ columns: ["__proto__", "constructor"], data: ... }
```

You can trigger:

* prototype pollution
* algorithmic failures
* schema poisoning

---

##### **Risk 6 — Infinite data transformations (if allowed)**

If you ever allow transforms like:

```
{ "transform": { "type": "repeat", "count": 999999999 } }
```

The manifest becomes an accidental **resource amplifier**.

---

#### 🛡 **5. How to make it safe (recommended best practices)**

###### ✔ Only allow data URLs from trusted, whitelisted domains

###### ✔ Only allow HTTPS

###### ✔ Reject `file://`, `javascript:`, `data:`, `blob:` schemes

###### ✔ Validate JSON schema rigorously

###### ✔ Cap data size (MB limits)

###### ✔ Cap row count

###### ✔ Cap column count

###### ✔ Cap number of series, points, transforms

###### ✔ Do not allow user-written expressions or scripts

###### ✔ Never execute the manifest on a server unless fully sandboxed

**Most importantly:**

###### ✔ Treat manifests as *data*, never as *code*.

---

#### 🎯 **Conclusion**

###### **Yes — allowing users to modify the data-loading manifest *can* be risky, but only if you remove the guardrails that prevent the manifest from becoming a computation or execution layer.**

ParaActions itself is safe because it doesn’t have the power to fetch data, alter schema, or mutate the host environment.

But a **data manifest** *can* be unsafe if:

* it fetches URLs,
* controls transformations,
* influences logic, or
* permits untrusted dynamic structures.

The key question is:

> “Is this JSON purely declarative metadata, or is it an execution surface?”

Keep it as the former, and you’re safe.


