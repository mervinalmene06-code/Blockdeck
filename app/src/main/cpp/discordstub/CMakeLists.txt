# No-op stand-in for libdiscord_partner_sdk.so. libgxcore.so is linked against it
# (BIND_NOW), so every imported symbol must exist for dlopen to succeed.
# Discord Rich Presence therefore does nothing; the real SDK is not redistributable.
file(STRINGS ${CMAKE_CURRENT_SOURCE_DIR}/symbols.txt DISCORD_STUB_SYMBOLS)
set(DISCORD_STUB_SRC ${CMAKE_CURRENT_BINARY_DIR}/discord_stub.cpp)
set(DISCORD_STUB_BODY "")
foreach(sym IN LISTS DISCORD_STUB_SYMBOLS)
    string(APPEND DISCORD_STUB_BODY "extern \"C\" __attribute__((visibility(\"default\"))) long ${sym}() { return 0; }\n")
endforeach()
file(WRITE ${DISCORD_STUB_SRC} "${DISCORD_STUB_BODY}")
add_library(discord_partner_sdk SHARED ${DISCORD_STUB_SRC})
