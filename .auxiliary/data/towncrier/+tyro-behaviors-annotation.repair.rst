Correct the declared type of the injected instance-behaviors
dataclass field from ``set[str]`` to ``frozenset[str]``, matching the
immutable value installed at runtime. The mismatch was fatal at CLI
construction for Tyro-based entry points (e.g., Agents Manager):
Tyro instantiates the default subcommand and rejects the ``frozenset``
default against the ``set[str]`` annotation. Sealed modules now also
record their behaviors as a ``frozenset``.
