from fastapi import FastAPI, Header, HTTPException, Request
from pydantic import BaseModel
import os, json, tempfile, requests
from datetime import datetime
from pathlib import Path

# Configure in env
API_KEY = os.environ.get("SERVER_API_KEY", "replace_server_api_key")
GITHUB_TOKEN = os.environ.get("GITHUB_TOKEN", "")  # server token for issue creation
GITHUB_REPO = os.environ.get("GITHUB_REPO", "")
STORAGE = Path(os.environ.get("STORAGE", "./backend_reports"))
STORAGE.mkdir(exist_ok=True)

app = FastAPI(title="Agent Report Receiver")

class AgentReport(BaseModel):
    agent: str
    timestamp: str
    pip_audit: dict
    safety: dict
    analyzer: dict

def verify_api_key(key: str):
    if not key or key != API_KEY:
        raise HTTPException(status_code=401, detail="Invalid API key")

@app.post("/api/reports")
async def receive_report(report: AgentReport, x_api_key: str = Header(None)):
    verify_api_key(x_api_key)
    # Save report
    fname = f"report_{report.agent}_{datetime.utcnow().strftime('%Y%m%d_%H%M%SZ')}.json"
    path = STORAGE / fname
    with open(path, "w", encoding="utf-8") as f:
        json.dump(report.dict(), f, indent=2)
    # Create GitHub issue (summary) and attach link to stored report
    issue_url = None
    if GITHUB_TOKEN and GITHUB_REPO:
        title = f"[AutoReport] {report.agent} - {datetime.utcnow().strftime('%Y-%m-%d')}"
        body = f"Agent: {report.agent}\nTimestamp: {report.timestamp}\n\n"
        # summary counts
        try:
            pip_list = json.loads(report.pip_audit.get("stdout", "[]") or "[]")
            body += f"pip-audit findings: {len(pip_list)}\n"
        except Exception:
            body += "pip-audit findings: unknown\n"
        try:
            safety_list = json.loads(report.safety.get("stdout", "[]") or "[]")
            body += f"safety findings: {len(safety_list)}\n"
        except Exception:
            body += "safety findings: unknown\n"
        body += f"\nFull report saved at server path: `{str(path)}`"
        headers = {"Authorization": f"token {GITHUB_TOKEN}", "Accept": "application/vnd.github.v3+json"}
        payload = {"title": title, "body": body, "labels": ["agent-report", "automated"]}
        try:
            r = requests.post(f"https://api.github.com/repos/{GITHUB_REPO}/issues", headers=headers, json=payload, timeout=15)
            if r.status_code in (200,201):
                issue_url = r.json().get("html_url")
        except Exception as e:
            print("Failed to create GitHub issue:", e)
    return {"saved": str(path), "issue": issue_url}
