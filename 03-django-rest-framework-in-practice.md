# Django & Django REST Framework in Practice

I spent 7+ years building enterprise apps with Django — a vendor payment platform, a vendor portal, and a document management system. Django gives you an ORM, admin, auth, and migrations out of the box; **DRF** turns it into a powerful API framework.

## 1. Serializers: validation lives here

~~~python
from rest_framework import serializers
from .models import Invoice

class InvoiceSerializer(serializers.ModelSerializer):
    class Meta:
        model = Invoice
        fields = ["id", "vendor", "amount", "status", "due_date"]
        read_only_fields = ["status"]

    def validate_amount(self, value):
        if value <= 0:
            raise serializers.ValidationError("Amount must be positive.")
        return value
~~~

## 2. ViewSets + Routers for clean CRUD

~~~python
from rest_framework import viewsets, permissions
from rest_framework.decorators import action
from rest_framework.response import Response

class InvoiceViewSet(viewsets.ModelViewSet):
    serializer_class = InvoiceSerializer
    permission_classes = [permissions.IsAuthenticated]

    def get_queryset(self):
        return Invoice.objects.select_related("vendor").filter(vendor__org=self.request.user.org)

    @action(detail=True, methods=["post"])
    def approve(self, request, pk=None):
        invoice = self.get_object()
        invoice.approve(by=request.user)
        return Response({"status": invoice.status})
~~~

~~~python
from rest_framework.routers import DefaultRouter

router = DefaultRouter()
router.register("invoices", InvoiceViewSet, basename="invoice")
urlpatterns = router.urls
~~~

## 3. Avoid the N+1 query problem

The most common Django performance bug:

~~~python
# ❌ One query per invoice to fetch the vendor
for invoice in Invoice.objects.all():
    print(invoice.vendor.name)

# ✅ One query with a JOIN
for invoice in Invoice.objects.select_related("vendor"):
    print(invoice.vendor.name)
~~~

Use **select_related** for foreign keys and **prefetch_related** for many-to-many / reverse relations.

## 4. Secure APIs with JWT

~~~python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 50,
}
~~~

## 5. Use transactions for money

~~~python
from django.db import transaction

@transaction.atomic
def mark_paid(invoice, payment_ref):
    invoice.status = "PAID"
    invoice.payment_ref = payment_ref
    invoice.save(update_fields=["status", "payment_ref"])
    PaymentLog.objects.create(invoice=invoice, ref=payment_ref)
~~~

Either everything is saved, or nothing is.

## 6. Offload slow work

Never send emails, generate reports, or transfer files inside a request. Push them to **Celery** (see my [Celery & Redis article](./12-background-jobs-with-celery-and-redis.md)).

## Django vs FastAPI — when I choose Django

- Need an admin panel and auth quickly
- Data-heavy CRUD apps with complex relations
- Team already familiar with the Django ecosystem

---
*Part of my [Backend Engineering Notes](./README.md) series.*
