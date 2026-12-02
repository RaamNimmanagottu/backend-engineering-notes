# Building Production REST APIs with FastAPI

I use FastAPI to build backend services for an IoT monitoring platform. It combines **speed**, **automatic validation**, and **free interactive docs** — here's how I structure a production-ready API.

## Why FastAPI?

- ⚡ Async support out of the box (built on Starlette)
- ✅ Request/response validation with Pydantic
- 📄 Auto-generated OpenAPI docs at /docs
- 🧩 Clean dependency injection

## 1. Define schemas with Pydantic

~~~python
from datetime import datetime
from pydantic import BaseModel, Field

class DeviceStatus(BaseModel):
    device_id: str
    site_id: str
    status: str = Field(pattern="^(online|offline|fault)$")
    last_seen: datetime

class DeviceStatusList(BaseModel):
    items: list[DeviceStatus]
    total: int
~~~

Invalid input is rejected automatically with a clear 422 response.

## 2. Keep routes thin with routers

~~~python
from fastapi import APIRouter, Depends, HTTPException, Query

router = APIRouter(prefix="/devices", tags=["devices"])

@router.get("/", response_model=DeviceStatusList)
async def list_devices(
    site_id: str,
    limit: int = Query(50, le=200),
    offset: int = 0,
    service: DeviceService = Depends(get_device_service),
):
    items, total = await service.list_by_site(site_id, limit, offset)
    return DeviceStatusList(items=items, total=total)

@router.get("/{device_id}", response_model=DeviceStatus)
async def get_device(device_id: str, service: DeviceService = Depends(get_device_service)):
    device = await service.get(device_id)
    if not device:
        raise HTTPException(status_code=404, detail="Device not found")
    return device
~~~

## 3. Use dependency injection

Dependencies make database sessions, auth, and services easy to swap in tests.

~~~python
async def get_db():
    async with SessionLocal() as session:
        yield session

def get_device_service(db=Depends(get_db)) -> DeviceService:
    return DeviceService(db)
~~~

## 4. Wire it together

~~~python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="Monitoring API", version="1.0.0")
app.add_middleware(CORSMiddleware, allow_origins=["https://dashboard.example.com"], allow_methods=["*"], allow_headers=["*"])
app.include_router(router, prefix="/api/v1")

@app.get("/health")
async def health():
    return {"status": "ok"}
~~~

## 5. Shape data for the frontend

Dashboards don't need raw device payloads. Aggregate on the backend and return only what the chart needs — smaller responses, faster UIs.

## 6. Test with TestClient

~~~python
from fastapi.testclient import TestClient

client = TestClient(app)

def test_health():
    response = client.get("/health")
    assert response.status_code == 200
~~~

## Production checklist

- [ ] Version your API (/api/v1)
- [ ] Paginate list endpoints
- [ ] Add a /health endpoint for load balancers
- [ ] Run with **Gunicorn + Uvicorn workers** behind Nginx
- [ ] Send logs and metrics to CloudWatch

---
*Part of my [Backend Engineering Notes](./README.md) series.*
