

# DNF
    ## Cleanup /boot - old kernels if unable to apply updates on /boot

    ### * List current kernels
    dnf list installed kernel*

    ### * Remove specific version
    sudo dnf remove kernel*6.7.11-200.fc39*


