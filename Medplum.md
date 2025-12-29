# Medplum Integration

DHTI now supports **Medplum** as an alternative FHIR server. Medplum is an open-source healthcare platform that provides a polished user interface and modern features out of the box.

## Why Medplum?
While the default HAPI FHIR server is excellent for pure data storage, Medplum offers:
- **Rich User Interface**: built-in admin console to browse and edit patient data.
- **Subscriptions**: easy-to-configure real-time updates when data changes.
- **Modern Stack**: built on Node.js and Postgres, making it familiar to many web developers.

## How to use it in DHTI
You can choose to use Medplum instead of or alongside other modules when setting up your stack.

```bash
# Add Medplum to your DHTI stack
npx dhti-cli compose add -m medplum
```

Once running, you can access the Medplum console to manage organizations, patients, and practitioners visually. This is especially helpful if you find the raw FHIR JSON data difficult to navigate.

## Integration
Medplum works seamlessly with the rest of DHTI. Your "elixirs" (backend apps) and "conches" (UI apps) can talk to Medplum just like they would any other FHIR server.
