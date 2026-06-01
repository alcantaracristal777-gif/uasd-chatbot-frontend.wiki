<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h2>📄 Documento: Despliegue del Chatbot UASD en la Nube</h2>
<h3>1. Preparación del entorno</h3>
<ul>
<li>Instalé <strong>Git</strong> en Windows para poder subir archivos a GitHub.</li>
<li>Organicé el proyecto en dos carpetas:
<pre><code>uasd-chatbot/
 ├── backend/
 │    ├── server.js
 │    ├── package.json
 └── frontend/
      ├── index.html
      ├── style.css
      └── app.js
</code></pre></li>
</ul>
<hr>
<h3>2. Configuración del repositorio en GitHub</h3>
<ul>
<li>Creé un repositorio llamado <strong>uasd-chatbot-backend</strong>.</li>
<li>Desde la carpeta <code>backend</code> ejecuté:
<pre><code class="language-bash">git init
git branch -M main
git remote add origin https://github.com/alcantaracristal777-gif/uasd-chatbot-backend.git
git add .
git commit -m "Subiendo backend del chatbot"
git push -u origin main
</code></pre></li>
<li>Con esto, los archivos del backend quedaron guardados en GitHub.</li>
</ul>
<hr>
<h3>3. Backend con Express y Groq Cloud</h3>
<p>Archivo <code>server.js</code>:</p>
<pre><code class="language-javascript">import express from "express";
import fetch from "node-fetch";

const app = express();
app.use(express.json());

// Ruta de prueba
app.get("/", (req, res) =&gt; {
  res.send("Backend del Chatbot UASD con Groq funcionando 🚀");
});

// Ruta principal de la IA
app.post("/ask", async (req, res) =&gt; {
  const { question } = req.body;

  try {
    const response = await fetch("https://api.groq.com/openai/v1/chat/completions", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${process.env.GROQ_API_KEY}`
      },
      body: JSON.stringify({
        model: process.env.MODEL_NAME || "llama3-8b-8192",
        messages: [{ role: "user", content: question }]
      })
    });

    const data = await response.json();
    const answer = data.choices?.[0]?.message?.content || "No se pudo generar respuesta";

    res.json({ answer });
  } catch (error) {
    console.error(error);
    res.status(500).json({ error: "Error al procesar la pregunta" });
  }
});

// Puerto dinámico de Render
const PORT = process.env.PORT || 3000;
app.listen(PORT, () =&gt; {
  console.log(`Servidor corriendo en puerto ${PORT}`);
});
</code></pre>
<p>Archivo <code>package.json</code>:</p>
<pre><code class="language-json">{
  "name": "uasd-chatbot-backend",
  "version": "1.0.0",
  "main": "server.js",
  "type": "module",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "node-fetch": "^3.3.2"
  }
}
</code></pre>
<hr>
<h3>4. Variables de entorno en Render</h3>
<p>En <strong>Settings → Environment</strong> añadí:</p>

Variable | Valor (ejemplo)
-- | --
GROQ_API_KEY | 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
MODEL_NAME | llama-3.1-8b-instant
PORT | Render lo asigna automáticamente
NODE_ENV | production
FRONTEND_URL | https://uasd-chatbot-frontend.vercel.app


<hr>
<h3>5. Conexión con Render</h3>
<ul>
<li>En Render creé un <strong>New Web Service</strong>.</li>
<li>Seleccioné el repositorio <code>uasd-chatbot-backend</code>.</li>
<li>Configuré:
<ul>
<li><strong>Root Directory:</strong> <code>.</code></li>
<li><strong>Build Command:</strong> <code>npm install</code></li>
<li><strong>Start Command:</strong> <code>node server.js</code></li>
<li><strong>Environment:</strong> Node.js</li>
</ul></li>
</ul>
<p>Render desplegó el backend y me dio una URL pública:</p>
<pre><code>https://uasd-chatbot-backend.onrender.com
</code></pre>
<hr>
<h3>6. Conexión con Vercel (Frontend)</h3>
<ul>
<li>Subí la carpeta <code>frontend</code> a un repositorio en GitHub.</li>
<li>En Vercel creé un nuevo proyecto conectado a ese repositorio.</li>
<li>En <code>app.js</code> configuré la llamada al backend:
<pre><code class="language-javascript">const response = await fetch("https://uasd-chatbot-backend.onrender.com/ask", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ question: userMessage })
});
</code></pre></li>
<li>Vercel desplegó el frontend con una URL pública:</li>
</ul>
<pre><code>https://uasd-chatbot-frontend.vercel.app
</code></pre>
<hr>
<h2>✅ Resultado final</h2>
<ul>
<li><strong>Backend</strong> corriendo en Render con Groq Cloud.</li>
<li><strong>Frontend</strong> corriendo en Vercel.</li>
<li>Ambos conectados mediante la ruta <code>/ask</code>.</li>
<li>El chatbot UASD funcionando en la nube 🚀.</li>
</ul>
<hr>
</body></html><!--EndFragment-->
</body>
</html>