#include <stdio.h>
#include <string.h>

#define MAX_REPARACIONES 100
#define LONG_NOMBRE 50
#define LONG_MATRICULA 20
#define LONG_AVERIA 100

// Tipo enumerado para el estado de la reparación
typedef enum {
    PENDIENTE = 1,
    EN_PROCESO,
    FINALIZADA,
    ENTREGADA
} EstadoReparacion;

// Estructura para almacenar una reparación
typedef struct {
    int id;
    char cliente[LONG_NOMBRE];
    char matricula[LONG_MATRICULA];
    char averia[LONG_AVERIA];
    float costoEstimado;
    float costoFinal;
    EstadoReparacion estado;
    int diasReparacion;
} Reparacion;

// Variables globales
Reparacion reparaciones[MAX_REPARACIONES];
int totalReparaciones = 0;

// Prototipos de funciones
void mostrarMenu(void);
void registrarReparacion(void);
void mostrarReparaciones(void);
void buscarReparacionPorID(void);
void cambiarEstadoReparacion(void);
void calcularCostoTotal(void);
int buscarIndicePorID(int id);
const char* estadoATexto(EstadoReparacion estado);
void limpiarBuffer(void);

int main(void) {
    int opcion;

    do {
        mostrarMenu();
        printf("Seleccione una opcion: ");
        scanf("%d", &opcion);
        limpiarBuffer();

        switch (opcion) {
            case 1:
                registrarReparacion();
                break;
            case 2:
                mostrarReparaciones();
                break;
            case 3:
                buscarReparacionPorID();
                break;
            case 4:
                cambiarEstadoReparacion();
                break;
            case 5:
                calcularCostoTotal();
                break;
            case 6:
                printf("\nSaliendo del sistema...\n");
                break;
            default:
                printf("\nOpcion no valida. Intente de nuevo.\n");
        }

    } while (opcion != 6);

    return 0;
}

// Procedimiento para mostrar el menú
void mostrarMenu(void) {
    printf("\n=============================================\n");
    printf(" SISTEMA DE GESTION Y SEGUIMIENTO DE REPARACIONES\n");
    printf("=============================================\n");
    printf("1. Registrar reparacion\n");
    printf("2. Mostrar todas las reparaciones\n");
    printf("3. Buscar reparacion por ID\n");
    printf("4. Cambiar estado de reparacion\n");
    printf("5. Calcular coste total\n");
    printf("6. Salir\n");
    printf("=============================================\n");
}

// Procedimiento para registrar una reparación
void registrarReparacion(void) {
    if (totalReparaciones >= MAX_REPARACIONES) {
        printf("\nNo se pueden registrar mas reparaciones.\n");
        return;
    }

    Reparacion nueva;
    int opcionEstado;

    printf("\n--- REGISTRAR REPARACION ---\n");

    printf("ID de la reparacion: ");
    scanf("%d", &nueva.id);
    limpiarBuffer();

    if (buscarIndicePorID(nueva.id) != -1) {
        printf("Error: ya existe una reparacion con ese ID.\n");
        return;
    }

    printf("Nombre del cliente: ");
    fgets(nueva.cliente, LONG_NOMBRE, stdin);
    nueva.cliente[strcspn(nueva.cliente, "\n")] = '\0';

    printf("Matricula del vehiculo: ");
    fgets(nueva.matricula, LONG_MATRICULA, stdin);
    nueva.matricula[strcspn(nueva.matricula, "\n")] = '\0';

    printf("Tipo de averia: ");
    fgets(nueva.averia, LONG_AVERIA, stdin);
    nueva.averia[strcspn(nueva.averia, "\n")] = '\0';

    printf("Coste estimado: ");
    scanf("%f", &nueva.costoEstimado);

    printf("Coste final: ");
    scanf("%f", &nueva.costoFinal);

    printf("Dias de reparacion: ");
    scanf("%d", &nueva.diasReparacion);

    printf("Estado (1.PENDIENTE  2.EN_PROCESO  3.FINALIZADA  4.ENTREGADA): ");
    scanf("%d", &opcionEstado);
    limpiarBuffer();

    if (opcionEstado < 1 || opcionEstado > 4) {
        printf("Estado no valido. Se asignara PENDIENTE por defecto.\n");
        nueva.estado = PENDIENTE;
    } else {
        nueva.estado = (EstadoReparacion) opcionEstado;
    }

    reparaciones[totalReparaciones] = nueva;
    totalReparaciones++;

    printf("\nReparacion registrada correctamente.\n");
}

// Procedimiento para mostrar todas las reparaciones
void mostrarReparaciones(void) {
    int i;

    if (totalReparaciones == 0) {
        printf("\nNo hay reparaciones registradas.\n");
        return;
    }

    printf("\n--- LISTADO DE REPARACIONES ---\n");

    for (i = 0; i < totalReparaciones; i++) {
        printf("\nReparacion #%d\n", i + 1);
        printf("ID: %d\n", reparaciones[i].id);
        printf("Cliente: %s\n", reparaciones[i].cliente);
        printf("Matricula: %s\n", reparaciones[i].matricula);
        printf("Averia: %s\n", reparaciones[i].averia);
        printf("Coste estimado: %.2f\n", reparaciones[i].costoEstimado);
        printf("Coste final: %.2f\n", reparaciones[i].costoFinal);
        printf("Dias de reparacion: %d\n", reparaciones[i].diasReparacion);
        printf("Estado: %s\n", estadoATexto(reparaciones[i].estado));
        printf("---------------------------------------------\n");
    }
}

// Procedimiento para buscar una reparación por ID
void buscarReparacionPorID(void) {
    int id;
    int indice;

    if (totalReparaciones == 0) {
        printf("\nNo hay reparaciones registradas.\n");
        return;
    }

    printf("\nIngrese el ID de la reparacion a buscar: ");
    scanf("%d", &id);
    limpiarBuffer();

    indice = buscarIndicePorID(id);

    if (indice == -1) {
        printf("Reparacion no encontrada.\n");
    } else {
        printf("\n--- REPARACION ENCONTRADA ---\n");
        printf("ID: %d\n", reparaciones[indice].id);
        printf("Cliente: %s\n", reparaciones[indice].cliente);
        printf("Matricula: %s\n", reparaciones[indice].matricula);
        printf("Averia: %s\n", reparaciones[indice].averia);
        printf("Coste estimado: %.2f\n", reparaciones[indice].costoEstimado);
        printf("Coste final: %.2f\n", reparaciones[indice].costoFinal);
        printf("Dias de reparacion: %d\n", reparaciones[indice].diasReparacion);
        printf("Estado: %s\n", estadoATexto(reparaciones[indice].estado));
    }
}

// Procedimiento para cambiar el estado de una reparación
void cambiarEstadoReparacion(void) {
    int id;
    int indice;
    int nuevoEstado;

    if (totalReparaciones == 0) {
        printf("\nNo hay reparaciones registradas.\n");
        return;
    }

    printf("\nIngrese el ID de la reparacion: ");
    scanf("%d", &id);

    indice = buscarIndicePorID(id);

    if (indice == -1) {
        printf("Reparacion no encontrada.\n");
        limpiarBuffer();
        return;
    }

    printf("Nuevo estado (1.PENDIENTE  2.EN_PROCESO  3.FINALIZADA  4.ENTREGADA): ");
    scanf("%d", &nuevoEstado);
    limpiarBuffer();

    if (nuevoEstado < 1 || nuevoEstado > 4) {
        printf("Estado no valido.\n");
        return;
    }

    reparaciones[indice].estado = (EstadoReparacion) nuevoEstado;
    printf("Estado actualizado correctamente.\n");
}

// Función para calcular el coste total
void calcularCostoTotal(void) {
    int i;
    float total = 0.0f;

    if (totalReparaciones == 0) {
        printf("\nNo hay reparaciones registradas.\n");
        return;
    }

    for (i = 0; i < totalReparaciones; i++) {
        total += reparaciones[i].costoFinal;
    }

    printf("\nEl coste total de las reparaciones es: %.2f\n", total);
}

// Función para buscar el índice de una reparación por ID
int buscarIndicePorID(int id) {
    int i;

    for (i = 0; i < totalReparaciones; i++) {
        if (reparaciones[i].id == id) {
            return i;
        }
    }

    return -1;
}

// Función para convertir el estado a texto
const char* estadoATexto(EstadoReparacion estado) {
    switch (estado) {
        case PENDIENTE:
            return "PENDIENTE";
        case EN_PROCESO:
            return "EN PROCESO";
        case FINALIZADA:
            return "FINALIZADA";
        case ENTREGADA:
            return "ENTREGADA";
        default:
            return "DESCONOCIDO";
    }
}

// Procedimiento para limpiar el buffer
void limpiarBuffer(void) {
    int c;
    while ((c = getchar()) != '\n' && c != EOF) {
    }
}
