# 🆕 Crear tu propia cuenta de AWS

> Esta guía es **opcional**. Si el organizador ya te proporcionó un usuario IAM y la URL de la consola, puedes saltar directamente a la [Parte 1 del workshop](README.md#1-prerrequisitos-instalaciones).
>
> Sigue esta guía si prefieres usar **tu propia cuenta** de AWS para conservar el acceso a la consola y seguir explorando después del evento.

---

## ¿Por qué crear tu propia cuenta?

| Con cuenta del workshop | Con tu propia cuenta |
|---|---|
| Acceso solo durante el evento | Acceso permanente |
| Recursos preconfigurados por el admin | Total control sobre tu cuenta |
| Sin tarjeta requerida | Puede requerir tarjeta (USD 1 temporal) |
| Ideal para solo aprender en el evento | Ideal para seguir practicando después |

---

## Antes de empezar

| Necesitas | Detalle |
|---|---|
| 📧 Correo nuevo | Un correo que **nunca** se haya usado para una cuenta de AWS |
| 📱 Celular | Para recibir códigos de verificación |
| 💳 Tarjeta (posible) | AWS puede pedirla para verificar identidad — retiene USD 1 temporal |

> ⚠️ Si ese correo ya tuvo una cuenta de AWS, **no** serás elegible para los créditos del Free Tier. Usa un correo nuevo.

---

## 1. Ir a la página de registro

1. Entra a <https://aws.amazon.com/> y haz clic en **Create an AWS Account**.
2. Elige **Sign up for AWS (new)** — es la experiencia simplificada con créditos incluidos.

> ⚠️ **No elijas** *Sign up for AWS (advanced)* — es para casos especiales y no tiene el Free plan automático.

---

## 2. Elegir cómo registrarte

Puedes usar tu correo o una cuenta existente:

- **Google, Apple, GitHub o Amazon** — AWS te redirige al proveedor y regresa automáticamente
- **Correo y contraseña** — el flujo clásico

> Si usas Google o GitHub, asegúrate de hacerlo en una ventana de incógnito para controlar qué cuenta se usa.

---

## 3. Completar el registro

1. Escribe tu **nombre** → **Continue**
2. Ingresa el **código de verificación** que llegó a tu correo
3. Crea una **contraseña** (mínimo 8 caracteres, con mayúsculas, minúsculas y números)
4. Completa tu **información de contacto** (dirección, país, teléfono)

> 🌎 **Región automática:** AWS asigna la región de tu proyecto según el país de tu dirección. Desde Perú se asigna **us-east-2 (Ohio)**, que es la que usamos en este workshop.

---

## 4. Verificación de identidad (si te la piden)

En algunos casos AWS solicita una tarjeta para verificar tu identidad:

- Se retiene **USD 1** temporalmente (3–5 días) y se devuelve
- **No se cobra nada** mientras estés en el Free plan
- No todas las cuentas pasan por este paso

---

## 5. ¡Listo! Tu primer proyecto

AWS crea tu **primer proyecto** y te lleva a la consola. 🎉

### Verificar región y créditos

1. **Región:** ve a <https://settings.aws.com> → **Project → Overview → Additional info** → debe decir **US East (Ohio) / us-east-2**
2. **Créditos:** en la consola → **Billing and Cost Management → Credits** → verás USD 100 del Free Tier
3. **Créditos extra:** en la consola → widget **Explore AWS** → filtra por **Earn AWS credits** → completa actividades para ganar hasta USD 100 más

---

## 6. Crear tu usuario IAM para la CLI

Una vez que tengas tu cuenta, sigue la [sección 3 del README principal](README.md#3-crear-un-usuario-iam-para-la-aws-cli) para crear tu usuario IAM y configurar la AWS CLI.

La única diferencia: en lugar de usar `WorkshopPiuraScopedPolicy`, puedes adjuntar `AdministratorAccess` en tu propia cuenta (ya que eres el dueño y no compartes recursos con nadie).

---

## 🔐 Seguridad de tu cuenta

Después de crear la cuenta, haz estas dos cosas:

1. **Activa MFA en el root user:** IAM → Security credentials → Multi-factor authentication → Assign MFA device
2. **No uses el root user para trabajar:** siempre usa el usuario IAM que creaste

---

⬅️ [Volver al workshop](README.md)
