# Proyecto

## Diagrama de flujo
(Pega aquí la imagen/diagrama Mermaid del Avance 1 y su explicación.)

## Clases principales

### 1) `Persona` (abstracta)
- **Propósito:** contener atributos comunes de Doctor y Paciente.
- **Variables:** `id`, `nombreCompleto`.
- **Métodos:** getters.

### 2) `Doctor`
- **Propósito:** representar a un doctor del consultorio.
- **Variables:** `especialidad`.
- **Métodos:** getters y `toString()`.

### 3) `Paciente`
- **Propósito:** representar a un paciente.
- **Métodos:** `toString()`.

### 4) `Cita`
- **Propósito:** representar una cita médica.
- **Variables:** `id`, `fechaHora`, `motivo`, `idDoctor`, `idPaciente`.
- **Notas:** se relaciona con doctor/paciente por ID para facilitar persistencia en CSV.

### 5) Persistencia (`persistence/*`)
- `CsvFileManager`: lectura/escritura de archivos con `try-with-resources`.
- `*RepositoryCsv`: repositorios para CRUD básico (guardar, listar, validar existencia).

### 6) Servicios (`service/*`)
- `AuthService`: valida credenciales de admins con SHA-256.
- `ClinicService`: reglas del negocio y flujo de altas/creación/listados.

### 7) Utilidades (`util/*`)
- `InputUtil`: lectura segura desde consola.
- `PasswordUtil`: hash SHA-256 para contraseñas.
