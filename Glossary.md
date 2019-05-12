In no particular order at the moment:

* _Hard-code._ The “trusted” Python code running on the server (multiplayer) or as an application on a player’s workstation (single player).

* _Soft-code._ Code stored within the database as in-game objects.

* _Search path._ The locations Callable objects will be collected from and the order in which they will be searched for matches. Defaults to: ‘{self, self.location, *self.location.ancestors}’