[Projekt Lombok Overview](https://projectlombok.org/features/index.html)
Neni treba generovat metody, ktere vypadaji vsude stejne.

Priklad entity:

    //lombok
    //vytvareni
    @NoArgsConstructor
    @RequiredArgsConstructor
    @AllArgsConstructor
    @Builder
    //gettery settery
    @Getter
    @Setter
    //dalsi
    @EqualsAndHashCode(of = {"firstName", "lastName"})
    //@EqualsAndHashCode(exclude = {"id", "flights"}) // druha moznost

    @Entity
    public class Steward {

        @Id
        @GeneratedValue(strategy = GenerationType.SEQUENCE)
        private Long id;

        @NotNull
        @lombok.NonNull // builder a konstruktory konrtoluji nullabilitu
        private String firstName;

        @NotNull
        @lombok.NonNull // builder a konstruktory konrtoluji nullabilitu
        private String lastName;

        @ManyToMany
        @lombok.Singular() // builder obsahuje metodu na pridani do kolekce
        private Set<Flight> flights = new HashSet<Flight>();

        // tohle bohuzel lombok neumi
        public void addFlight(Flight flight) {
            this.flights.add(flight);
        }

        public void removeFlight(Flight flight) {
            this.flights.remove(flight);
        }

    }

Priklad pouziti

    public static void main(String[] args) {

        // vyuziti builderu
        Steward steward = Steward.builder()
                .id(0L)
                .firstName("Jan")
                .lastName("Novak")
                .flight(new Flight())
                .build();

        Steward anotherSteward = new Steward(1L, "Jan", "Novak", Collections.<Flight>emptySet());

        if (steward.equals(anotherSteward)) {
            System.out.println("Objekty jsou si businesslogicky rovny");
        }

        if (steward.hashCode() == anotherSteward.hashCode()) {
            System.out.println("a produkuji stejny hashcode");
        }

    }