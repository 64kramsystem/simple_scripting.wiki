In order to store encrypted values in the configuration files, use:

    require 'simple_scripting/configuration'
    SimpleScripting::Configuration::Value.new('encrypted_text', 'encryption_key').encrypted

and store the resulting value (in this case `FD4A80u4VWEvhDDLGxiaQ+dFOd4/JguI`) in the configuration file.

When loading the value (`configuration.param_name.decrypted`), the decrypted value (`encrypted_text`) will be returned.