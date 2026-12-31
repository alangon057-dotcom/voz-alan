# Voz Alan

Motor de texto a voz (TTS) para Android, con la voz de Alan González.

- Paquete: `com.vozalan.motor`
- Base: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) TTS engine (Apache-2.0) + piper-phonemize
- Modelo: Piper medium, fine-tune de `es_AR` entrenado con grabaciones de Alan
- Actualización: la app consulta `version.txt` en el último release, baja el APK, verifica el sha256 y abre el instalador.

## Formato de version.txt

1. versionCode (entero)
2. URL del APK
3. versionName
4. sha256 del APK
5. notas de la versión
