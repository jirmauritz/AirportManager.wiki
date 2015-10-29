_@Deprecated_
Team decided not to use lombok

[Projekt Lombok Overview](https://projectlombok.org/features/index.html)
No need for method generating, if they look the same everywhere.

Entity example:

    //lombok
    //creation
    @NoArgsConstructor
    @RequiredArgsConstructor
    @AllArgsConstructor
    @Builder
    //getters setters
    @Getter
    @Setter
    //more
    @EqualsAndHashCode(of = {"firstName", "lastName"})
    //@EqualsAndHashCode(exclude = {"id", "flights"}) // second option

    @Entity
    public class Steward {

        @Id
        @GeneratedValue(strategy = GenerationType.SEQUENCE)
        private Long id;

        @NotNull
        @lombok.NonNull // builder and constructors check for null
        private String firstName;

        @NotNull
        @lombok.NonNull // builder and constructors check for null
        private String lastName;

        @ManyToMany
        @lombok.Singular() // builder contains method for adding into collection
        private Set<Flight> flights = new HashSet<Flight>();

        // unfortunately, this lombok can't do
        public void addFlight(Flight flight) {
            this.flights.add(flight);
        }

        public void removeFlight(Flight flight) {
            this.flights.remove(flight);
        }

    }

Usage example

    public static void main(String[] args) {

        // usage of builder
        Steward steward = Steward.builder()
                .id(0L)
                .firstName("Jan")
                .lastName("Novak")
                .flight(new Flight())
                .build();

        Steward anotherSteward = new Steward(1L, "John", "Doe", Collections.<Flight>emptySet());

        if (steward.equals(anotherSteward)) {
            System.out.println("Objects are business-logical equal");
        }

        if (steward.hashCode() == anotherSteward.hashCode()) {
            System.out.println("and produces same hashcode");
        }

    }