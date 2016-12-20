## Code Structure 

 (Sheena - A little bit of bikeshedding...)

 * Binary: `cmd/ttbot`
   * `Config`, `Bot`

 * Packages:
   * `pkg/proto/irc` - IRC protocol implementation
   * `pkg/tt` - Core Objects and Interfaces
      * `Message`, `Room`, `User`, `Topic`
      * `Handler`, `Rule`, `Plugin`
   * `pkg/tt/mux` - Router implementation
   * `pkg/tt/plugin` - Plugin system implementation