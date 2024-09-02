## Example of how to add a new JSONRPC method to v17

0. Start a local btc node using `contrib/run_bitcoind.sh start v17`

1. Add the type to `json/src/v17/blockchain.rs` (and implement `into_model()`)
2. Re-export it from `json/src/v17/mod.rs`

3. Add the type to `json/src/model/blockchain.rs`
4. Re-export it from `model/mod.rs`

5. Add `impl_client_v17__getblockhash` to `client/src/client_sync/v17/blockchain.rs`
6. Call the macro in client/src/client_sync/v17/mod.rs

7. Add `impl_test_v17__getblockhash ` to `integration_test/src/v17/blockchain.rs`
8. Call the macro in `integration_test/tests/v17_api.rs`

9. Check it off in `json/src/v17/mod.rs`
10. Run the formatter
11. Run the test with `cargo test --features=0_17_1 get_block_hash`

