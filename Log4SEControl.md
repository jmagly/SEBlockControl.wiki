Arg Format

    --name::<MySystemName> --severity::<Debug|[Info]|Warning|error|fatal> --message::<MyMessage>
    --severity::Debug --message::This is my debug message, there are many like it but this one is mine!
    --severity::Info --message::Here is some info, I hope it is what you need!
    --severity::Warn --message::WARNING - something kind of bad has happened - you might want to check this out
    --severity::Error --message::ERROR - something bad has happened - fix it before it gets worse
    --severity::Fatal --message::FATAL - something REAL bad has happened - ABANDON SHIP!
    --clear --severity::Fatal --message::FATAL - something REAL bad has happened - ABANDON SHIP!
    --clear


Using forward control

    --forwardTo::CPU-OfficeDev1 --severity::Fatal --message::FATAL - something REALL bas has happened - ABANDON SHIP!