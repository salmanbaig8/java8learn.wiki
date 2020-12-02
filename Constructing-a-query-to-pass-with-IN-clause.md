// generate id numbers string separated by comma to pass in query IN Clause.
            String ids = numberslist.stream()
                    .map(id -> String.valueOf(id))
//delimeter, prefix and suffix
                    .collect(Collectors.joining(",", "(", ")"));

            query = query.replace("(?)", ids);