
#  Reflection Answers

### 1. Why is allowing extra columns more realistic?

In my understanding, in real-world data pipelines the data keeps changing over time. New columns can be added, like `delivery_city` or `payment_method`.

If we don’t allow extra columns, the pipeline will fail again and again even when the important data is correct. So it is better to check only the required columns and ignore extra ones.



### 2. When is a stricter schema useful?

A stricter schema is useful when the data must follow an exact structure.

For example:

 in banking or financial systems
 in machine learning models
 when there is a fixed data contract between teams

In these cases, even extra or missing columns can create problems, so strict validation is needed.



# Checkpoint Questions

### 1. Why is checking file existence not enough?

Checking only if the file exists is not enough because:

 the file can be empty
 or the structure can be wrong

So we also need to check if the file is actually usable, otherwise the pipeline may fail later.



### 2. What is the purpose of REQUIRED_COLUMNS?

The purpose of `REQUIRED_COLUMNS` is to define the minimum columns needed for the pipeline.

If any of these columns are missing, the pipeline should stop immediately because the data is incomplete.



### 3. Why do we use csv.DictReader?

We use `csv.DictReader` because:

 it automatically reads the header
 it allows us to access columns by name

Reading manually is more error-prone, but DictReader is safer and cleaner.



### 4. What is the difference between controlled failure and confusing downstream failure?

Controlled failure:

 happens early
 gives a clear error message
 easy to understand the issue

Confusing downstream failure:

 happens later in the pipeline
 harder to debug
 unclear where the problem started

So early validation is better.



### 5. Why is logging important before raising an error?

Logging is important because:

 it shows what the pipeline was doing
 it gives context before the error
 it makes debugging easier

Without logging, it is difficult to understand what went wrong.

