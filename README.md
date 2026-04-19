/* Reset & Basis */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
  background: #f6f8fa;
  color: #24292e;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  min-height: 100vh;
  padding: 40px 20px;
}

/* Layout */
.container {
  max-width: 400px;
  width: 100%;
}

header {
  text-align: center;
  margin-bottom: 30px;
}
.logo {
  width: 60px;
  display: block;
  margin: 0 auto 10px;
}
h1 {
  font-size: 1.5rem;
  font-weight: 600;
}

/* Action-Buttons */
.actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 30px;
}
.btn {
  padding: 10px 14px;
  font-size: 1rem;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s;
}
.btn.primary {
  background: #2ea44f;
  color: white;
}
.btn.primary:hover {
  background: #2c974b;
}
.btn.secondary {
  background: white;
  color: #24292e;
  border: 1px solid #d1d5da;
}
.btn.secondary:hover {
  background: #f3f4f6;
}

/* Recent List */
.recent h2 {
  font-size: 1.2rem;
  margin-bottom: 10px;
}
.recent ul {
  list-style: none;
}
.recent li + li {
  margin-top: 6px;
}
.recent a {
  text-decoration: none;
  color: #0366d6;
}
.recent a:hover {
  text-decoration: underline;
}
