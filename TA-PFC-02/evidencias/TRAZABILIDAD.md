# Trazabilidad entre evidencias y requisitos — TA-PFC-02

Este archivo cierra el enlace de trazabilidad del proyecto DentiTech: cada evidencia de campo queda asociada a por lo menos un requisito funcional, y cada requisito con fuente de campo queda asociado a su evidencia y caso de uso. Los originales son privados. La ubicación institucional prevista corresponde a carpetas `@uteq.edu.ec` (`DentiTech_Evidencias_PFC-02` en **Restringido**); aquí solo constan los códigos del manifiesto (`evidencias/MANIFIESTO.md`).

## 1. Evidencia → requisitos

| Código | Rol / Tipo | Entrevistador(a) | Requisitos que sostiene | Observación |
| :--- | :--- | :--- | :--- | :--- |
| `MED-ODO-01` | Odontólogo | Landy | `RF-01`, `RF-02`, `RF-04`, `RF-07` | Entrevista parcial (P1, P2, P4, P6). |
| `MED-ODO-02` | Odontóloga | Landy | `RF-01`, `RF-02`, `RF-03`, `RF-04`, `RF-11`, `RF-18` | Entrevista parcial (9 ítems; término «bono» por confirmar en audio). |
| `MED-ODO-03` | Odontólogo | Frixon | `RF-01` a `RF-17`, `RNF-01` | Doce preguntas documentadas. Respaldo parcial, sin audio ni video en custodia solo tiene transcripción y consentimiento. |
| `EXT-PAC-01` | Paciente | Landy | `RF-02`, `RF-04`, `RF-05`, `RF-08`, `RF-11`, `RF-15`, `RF-18` | Entrevista parcial (P1, P7, P8 pendientes). |
| `EXT-PAC-02` | Paciente | Landy | `RF-02`, `RF-04`, `RF-08`, `RF-10`, `RF-11`, `RF-15`, `EXC-01` | Entrevista parcial (P4, P7, P8 pendientes). |
| `EXT-PAC-03` | Paciente | Frixon | `RF-02`, `RF-03`, `RF-04`, `RF-05`, `RF-06`, `RF-08`, `RF-10`, `RF-11`, `RF-12`, `RF-15`, `RNF-01`, `RNF-02` | Entrevista completa (12 preguntas; audio, Google Meet, transcripción y consentimiento). |
| `EXT-PAC-04` | Paciente | Frixon | `RF-02`, `RF-03`, `RF-04`, `RF-05`, `RF-06`, `RF-11`, `RF-12`, `RF-15`, `RNF-02`, `RNF-03` | Entrevista completa (12 preguntas; audio, Google Meet, transcripción y consentimiento). |
| `EXT-PAC-05` | Paciente | Frixon | `RF-02`, `RF-04`, `RF-05`, `RF-06`, `RF-08`, `RF-11`, `RF-15`, `RNF-01`, `RNF-02` | Entrevista completa (12 preguntas; audio, Google Meet, transcripción y consentimiento). |
| `EXT-PAC-06` | Participante externo | Kevin | RF-02, RF-03, RF-11 | EV-29 a EV-31. P2–P3 y P9. Solicitud por WhatsApp, elección entre horarios ofrecidos y comunicación del costo total. |
| `EXT-PAC-07` | Participante externo | Kevin | RF-02, RF-04, RF-16, RNF-03 | EV-32 a EV-34. P2, P4–P5 y P12. Reserva web con dificultades para confirmar. La experiencia de cancelación sugiere explicar las condiciones antes de confirmar. |
| `EXT-PAC-08` | Participante externo | Kevin | RF-02, RF-03, RF-04 | EV-35 a EV-37. P2–P5. Consulta de horarios por mensajería, espera de respuesta y cambio de cita con anticipación. |
| `EXT-PAC-09` | Participante externo | Kevin | RF-02, RF-08, RF-15 | EV-38 a EV-40. P2, P11–P12. Solicitud presencial o por mensajería, interés en recordatorios automáticos y acceso restringido a la información. |
| `DOC-E1-A`, `DOC-E1-B` | Primer contacto | Kevin Contreras | Contexto de la elicitación | Gestión del 21/11/2026. La reunión y la aceptación formal siguen pendientes. Sin validación de requisitos por la clínica. |
| `INS-01/02` | Guiones editables | Equipo | `RF-01` a `RF-18`, `RNF-01` a `RNF-03` | Instrumentos aplicados; no son fuente de hallazgos por sí mismos. |

## 2. Requisito → evidencia

| Requisito | Evidencia / fuente | Caso de uso | MoSCoW | Entrevistador(a) |
| :--- | :--- | :--- | :--- | :--- |
| `RF-01` | `MED-ODO-01`, `02`, `03` | `CU-01`, `CU-04`, `CU-05` | Must | Landy, Frixon |
| `RF-02` | `MED-ODO-01`, `02`, `03`; `EXT-PAC-01`–`05`; `EXT-PAC-06`, `EXT-PAC-07`, `EXT-PAC-08`, `EXT-PAC-09` | `CU-01`, `CU-03` | Must | Landy, Frixon, Kevin |
| `RF-03` | `MED-ODO-02`, `03`; `EXT-PAC-03`, `04`; `EXT-PAC-06`, `EXT-PAC-08` | `CU-01`, `CU-02` | Must | Landy, Frixon, Kevin |
| `RF-04` | `MED-ODO-01`, `02`, `03`; `EXT-PAC-01`–`05`; `EXT-PAC-07`, `EXT-PAC-08` | `CU-02` | Must | Landy, Frixon, Kevin |
| `RF-05` | `EXT-PAC-01`, `03`, `04`, `05` | `CU-01`, `CU-02`, `CU-03` | Must | Landy, Frixon |
| `RF-06` | `MED-ODO-03`; `EXT-PAC-03`, `04`, `05` | `CU-02` | Should | Frixon |
| `RF-07` | `MED-ODO-01`, `03` | `CU-05` | Must | Landy, Frixon |
| `RF-08` | `MED-ODO-03`; `EXT-PAC-01`, `02`, `03`, `05`; `EXT-PAC-09` | `CU-03` | Should | Landy, Frixon, Kevin |
| `RF-09` | `MED-ODO-03` | `CU-05` | Must | Frixon |
| `RF-10` | `MED-ODO-03`; `EXT-PAC-02`, `03` | `CU-03`, `CU-04`, `CU-05` | Should | Landy, Frixon |
| `RF-11` | `MED-ODO-02`, `03`; `EXT-PAC-01`–`05`; `EXT-PAC-06` | `CU-04` | Must | Landy, Frixon, Kevin |
| `RF-12` | `EXT-PAC-03`, `04` | `CU-04` | Should | Frixon |
| `RF-13` | `MED-ODO-03` | `CU-05`, `CU-06` | Should | Frixon |
| `RF-14` | `MED-ODO-03` | `CU-06` | Could | Frixon |
| `RF-15` | `MED-ODO-03`; `EXT-PAC-01`–`05`; `EXT-PAC-09` | Todos | Must | Landy, Frixon, Kevin |
| `RF-16` | `MED-ODO-03`; `EXT-PAC-07` | `CU-01`, `CU-02` | Should | Frixon, Kevin |
| `RF-17` | `MED-ODO-03` | `CU-06` | Could | Frixon |
| `RF-18` | `MED-ODO-02`; `EXT-PAC-01` | `CU-01` | Should | Landy |
| `RNF-01` | MED-ODO-03, EXT-PAC-03, EXT-PAC-05 | CU-01, CU-03 | Should | Frixon |
| `RNF-02` | EXT-PAC-03 a EXT-PAC-05 | CU-03, CU-04 | Must | Frixon |
| `RNF-03` | EXT-PAC-04, EXT-PAC-07 | CU-01, CU-04 | Should | Frixon, Kevin |
| `EXC-01` | `MED-ODO-03` (P9) vs. `EXT-PAC-02` (P12) | — (fuera de alcance) | Won't | Landy, Frixon |

## 3. Qué no se traza y por qué

- Sesiones S1, S2 y S3 (Admin., Recepción, Higienista, Contabilidad y Proveedor): No ejecutadas aún; sus reglas detalladas quedan como provisionales para la siguiente iteración.
- Observación directa en sillón: No ejecutada; no existen actas de observación en esta entrega.
- Fragmentos pendientes de audio en Landy: Las preguntas sin respuesta en `MED-ODO-01`, `MED-ODO-02`, `EXT-PAC-01` y `EXT-PAC-02` no se usan para sustentar requisitos.

## 4. Cómo verificar

1. Abrir `evidencias/MANIFIESTO.md` y ubicar el ID de la evidencia (`EV-xx` o código de sesión).
2. Calcular la huella del archivo privado con `Get-FileHash -Algorithm SHA256` y compararla con la registrada.
3. Buscar el requisito en `TA-PFC-02/main.pdf` (Secciones 4 y 8) y en la tabla de este archivo.
4. Comprobar que el caso de uso (`CU-01` a `CU-06`) y la prioridad MoSCoW coinciden en este archivo y en las tablas del informe. Revisar los actores y casos en el diagrama UML.

Las entrevistas sustentan los requisitos candidatos. DOC-E1 documenta la coordinación del contacto y los guiones describen el método empleado. Ambas fuentes se distinguen de los testimonios de campo.
