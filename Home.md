Welcome to the java8learn wiki!


			Flux<String> names =Flux.just("salman", "paps", "Kej", "mono", "Ash", "Meen", "Sush");
Flux<Reservation> map = names.map(name -> new Reservation(null, name)); // for every name creation a new reservation:
map.flatMap(r -> this.reservationRepo.save(r)); //flatmap for every reservation created save it to repo
or // Flux<Reservation> reservationFlux =	map.flatMap(this.reservationRepo::save);
