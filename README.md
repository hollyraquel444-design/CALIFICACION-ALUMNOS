def obtener_datos_alumno():
    nombre = input("Ingrese el nombre del alumno: ")
    matricula = input("Ingrese la matrícula del alumno: ")
    return nombre, matricula

def obtener_calificaciones(num_materias):
    calificaciones = []
    for i in range(num_materias):
        while True:
            try:
                calif = float(input(f"Ingrese la calificación para la materia {i+1}: "))
                if calif < 0 or calif > 10:
                    print("La calificación debe estar entre 0 y 10. Intente de nuevo.")
                else:
                    calificaciones.append(calif)
                    break
            except ValueError:
                print("Ingrese un número válido para la calificación.")
    return calificaciones

def evaluar_alumno(calificaciones):
    aprobado = all(calif >= 6 for calif in calificaciones)
    return "Aprobado" if aprobado else "Reprobado"

def main():
    while True:
        try:
            num_alumnos = int(input("Ingrese el número de alumnos: "))
            if num_alumnos <= 0:
                print("El número de alumnos debe ser mayor que 0. Intente de nuevo.")
            else:
                break
        except ValueError:
            print("Ingrese un número válido para el número de alumnos.")

    while True:
        try:
            num_materias = int(input("Ingrese el número de materias: "))
            if num_materias <= 0:
                print("El número de materias debe ser mayor que 0. Intente de nuevo.")
            else:
                break
        except ValueError:
            print("Ingrese un número válido para el número de materias.")

    for _ in range(num_alumnos):
        nombre, matricula = obtener_datos_alumno()
        calificaciones = obtener_calificaciones(num_materias)
        estado = evaluar_alumno(calificaciones)
        print(f"\nAlumno: {nombre}")
        print(f"Matrícula: {matricula}")
        print(f"Calificaciones: {calificaciones}")
        print(f"Estado: {estado}\n")

if __name__ == "__main__":
    main()
