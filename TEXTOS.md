# Textos de la app de alquiler

Todos los textos que ven las familias, en el orden en que aparecen. Para pedir un cambio, indica el número y cómo quieres que quede.

## 1. Formulario de solicitud (`index.html`)

| # | Zona | Texto actual |
|---|---|---|
| 1 | Título | Solicitud para el piso en alquiler |
| 2 | Subtítulo | 700 € piso + 80 € garaje · Trastero opcional 60 € · Disponible desde el 30/12/2026 · 1 mes de fianza + 2 meses de garantía adicional. |
| 3 | Requisitos | Requisitos obligatorios |
| 4 | Requisitos | Una sola unidad familiar. |
| 5 | Requisitos | Ingresos netos familiares superiores a 2.400 €/mes. |
| 6 | Requisitos | Al menos un titular con más de 2 años de antigüedad laboral. |
| 7 | Requisitos | Ninguna mascota. |
| 8 | Contacto | Contacto |
| 9 | Contacto | Nombre de la persona de contacto * |
| 10 | Contacto | Móvil con WhatsApp * |
| 11 | Contacto | (ejemplo en la casilla) 600 123 456 (extranjero: +prefijo) |
| 12 | Familia | Unidad familiar |
| 13 | Familia | Mayores de edad * |
| 14 | Familia | Menores |
| 15 | Cada adulto | Adulto 1, Adulto 2… |
| 16 | Cada adulto | Nombre y apellidos * |
| 17 | Cada adulto | Nombre de pila o cómo prefiere que le llamemos (opcional) |
| 18 | Cada adulto | Salario/ingreso neto mensual (€) * |
| 19 | Cada adulto | Situación laboral * — opciones: Indefinido, Funcionario, Temporal, Fijo discontinuo, Autónomo, Pensionista, Sin ingresos laborales |
| 20 | Cada adulto | Empresa |
| 21 | Cada adulto | Fecha de inicio en el puesto (mes y año) |
| 22 | Vivienda | Vivienda y visita |
| 23 | Vivienda | ¿Desea también el trastero (+60 €/mes)? * — opciones: Sí, No, Me lo pensaría tras la visita |
| 24 | Vivienda | Fecha de entrada deseada * |
| 25 | Vivienda | ¿Qué tardes puede visitar el piso? * |
| 26 | Vivienda | Martes 29 de diciembre (tarde) |
| 27 | Vivienda | Miércoles 30 de diciembre (tarde) |
| 28 | Confirmaciones | Confirmaciones |
| 29 | Confirmaciones | Confirmo que somos una sola unidad familiar. * |
| 30 | Confirmaciones | Confirmo que no tenemos ninguna mascota ni la tendremos en la vivienda. * |
| 31 | Confirmaciones | Declaro que los datos son ciertos y podré acreditarlos (nóminas, contrato, DNI) si soy preseleccionado. * |
| 32 | Confirmaciones | Acepto ser contactado por WhatsApp/teléfono para este proceso. * |
| 33 | Confirmaciones | He leído y acepto la información sobre protección de datos. * |
| 34 | Protección de datos | Protección de datos. Responsable: Esteban Peñalver Peña — contacto: por WhatsApp, al mismo número con el que ha contactado por el anuncio. Finalidad: valorar su solicitud de alquiler y organizar la visita. Base: su consentimiento y la aplicación de medidas precontractuales a petición suya. No se ceden datos a terceros; se almacenan en Google (Google Workspace) como proveedor. Conservación: todos los datos de este formulario se borrarán al terminar el proceso de selección y, en todo caso, antes del 10 de enero de 2027 (al inquilino elegido solo se le pedirán de nuevo los necesarios para el contrato). Puede ejercer acceso, rectificación, supresión, oposición, limitación y portabilidad en el contacto indicado, y reclamar ante la AEPD (aepd.es). No se solicita nacionalidad ni datos especialmente protegidos. |
| 35 | Botón | Enviar solicitud |
| 36 | Pie | Si envía otra solicitud con el mismo móvil, se sustituirá la anterior. |

## 2. Mensajes del formulario al enviar

| # | Cuándo sale | Texto actual |
|---|---|---|
| 37 | Falta algo | Revise: *(lista de lo que falta)*. |
| 38 | Enviando | Enviando… |
| 39 | Enviada | Solicitud recibida. ¡Gracias! Si es preseleccionado, recibirá un WhatsApp para elegir hora de visita. |
| 40 | Reenviada (mismo móvil) | Solicitud actualizada. ¡Gracias! |
| 41 | Error | No se pudo enviar: *(motivo)* |

Lo que puede aparecer en el nº 37: nombre de contacto · móvil válido · datos del adulto N · fecha de inicio del adulto N · si desea trastero · fecha de entrada (desde el 30/12) · tarde de visita · todas las confirmaciones.

## 3. Página de reservas (`reservas.html`)

| # | Cuándo sale | Texto actual |
|---|---|---|
| 42 | Título | Reserva de visita al piso |
| 43 | Al abrir | Cargando horarios… |
| 44 | Sin horarios aún | Hola *(nombre)*. Los horarios de visita aún no están publicados. Vuelva a abrir este enlace más tarde. |
| 45 | Para elegir | Hola *(nombre)*. Elija un horario libre para visitar el piso. |
| 46 | Al pulsar una hora | ¿Reservar *(día · hora)*? |
| 47 | Ya reservado | Hola *(nombre)*. **Su visita: *(día · hora)*** · Dirección: *(dirección)* · Puede cambiarla eligiendo otro horario libre. |
| 48 | Botón | Cancelar mi visita |
| 49 | Al cancelar | ¿Seguro que quiere cancelar su visita? |
| 50 | Guardando | Guardando… |
| 51 | Días | Martes 29 de diciembre · Miércoles 30 de diciembre |

## 4. Mensajes de WhatsApp (los envías tú desde la hoja)

| # | Mensaje | Texto actual |
|---|---|---|
| 52 | Invitación | Hola *(nombre)*, soy Esteban. Su solicitud para el piso ha sido preseleccionada. Elija aquí día y hora de visita: *(enlace personal)* |
| 53 | Recordatorio | Hola *(nombre)*, le recuerdo su visita al piso: *(día · hora)*, en *(dirección)*. Si no puede venir, cambie o cancele aquí: *(enlace personal)* |

## 5. Avisos de error del sistema

| # | Cuándo sale | Texto actual |
|---|---|---|
| 54 | Plazo cerrado (28/12 23:59) | El plazo de solicitudes ha terminado. |
| 55 | Sin aceptar privacidad/WhatsApp | Debe aceptar la protección de datos y el contacto por WhatsApp. |
| 56 | Sin confirmar requisitos | Debe confirmar los requisitos obligatorios. |
| 57 | Móvil mal escrito | Número de móvil no válido |
| 58 | Sin adultos | Indique al menos un adulto. |
| 59 | Enlace de reserva no válido | Enlace no válido o no invitado. |
| 60 | Hora ya cogida | Ese horario acaba de ocuparse. Elija otro. |
| 61 | Hora inexistente | Horario no válido. |

Los nº 1–51 están en GitHub (se cambian al momento). Los nº 52–61 están en el script de Google (requieren publicar una nueva versión).
