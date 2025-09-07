package com.mycompany.mavenproject5;

import java.util.*;

public class Mavenproject5 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Set<String> equipos = new HashSet<>();
        List<Jugador> jugadores = new ArrayList<>();

        while (true) {
            System.out.println("\nMenú del Torneo:");
            System.out.println("1. Registrar equipo");
            System.out.println("2. Registrar jugador");
            System.out.println("3. Mostrar todos los jugadores");
            System.out.println("4. Mostrar jugadores por equipo");
            System.out.println("5. Salir");
            System.out.print("Elige una opción: ");
            int opcion = scanner.nextInt();
            scanner.nextLine(); // limpiar buffer

            switch (opcion) {
                case 1 -> {
                    System.out.print("Nombre del equipo: ");
                    String equipo = scanner.nextLine();
                    if (equipos.add(equipo)) {
                        System.out.println("Equipo registrado.");
                    } else {
                        System.out.println("El equipo ya existe.");
                    }
                }
                case 2 -> {
                    System.out.print("Nombre del jugador: ");
                    String nombre = scanner.nextLine();
                    System.out.print("Edad: ");
                    int edad = scanner.nextInt();
                    scanner.nextLine();
                    System.out.print("Posición: ");
                    String posicion = scanner.nextLine();
                    System.out.print("Número de camiseta: ");
                    int numero = scanner.nextInt();
                    scanner.nextLine();
                    System.out.print("Equipo: ");
                    String equipoJugador = scanner.nextLine();

                    if (!equipos.contains(equipoJugador)) {
                        System.out.println("Ese equipo no está registrado.");
                    } else {
                        Jugador jugador = new Jugador(nombre, edad, posicion, numero, equipoJugador);
                        jugadores.add(jugador);
                        System.out.println("Jugador registrado.");
                    }
                }
                case 3 -> {
                    System.out.println("\nLista de jugadores:");
                    for (Jugador j : jugadores) {
                        System.out.println(j);
                    }
                }
                case 4 -> {
                    System.out.print("Nombre del equipo: ");
                    String equipoConsulta = scanner.nextLine();
                    System.out.println("Jugadores del equipo " + equipoConsulta + ":");
                    for (Jugador j : jugadores) {
                        if (j.getEquipo().equals(equipoConsulta)) {
                            System.out.println(j);
                        }
                    }
                }
                case 5 -> {
                    System.out.println("Gracias por usar el sistema del torneo.");
                    return;
                }
                default -> System.out.println("Opción inválida.");
            }
        }
    }
}

