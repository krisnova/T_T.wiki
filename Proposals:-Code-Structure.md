## Code Structure 

 (Sheena - A little bit of bikeshedding...)

 * Binary: `cmd/$name_of_binary`
   * `Config`, `Bot`

 * Packages:
   * `pkg/proto/irc` - IRC protocol implementation
   * `pkg/t_t` - Core Objects and Interfaces
      * `Message`, `Room`, `User`, `Topic`
      * `Handler`, `Rule`, `Plugin`
   * `pkg/t_t/mux` - Router implementation
   * `pkg/t_t/plugin` - Plugin system implementation