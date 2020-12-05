List<Integer> range = IntStream.rangeClosed(start, end)
    .boxed().collect(Collectors.toList());

List<Integer> numbers = Stream.iterate(1, n -> n + 1)
                              .limit(10)
                              .collect(Collectors.toList());