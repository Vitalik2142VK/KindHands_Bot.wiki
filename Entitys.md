# Photo (абстрактный класс)

___Наследники:___ `AnimalPhoto`, `ReportAnimalPhoto`

___Поля:___

    private Long id;

    private String filePath;

    private long fileSize;

    private String mediaType;

    private byte[] data;


# TamedAnimal (абстрактный класс)

___Наследники:___ `TamedCat`, `TamedDog`

___Поля:___

    private long id;

    private User user; (@OneToOne, @JoinColumn(name = "user_id"))

    private Animal animal; (@OneToOne, @JoinColumn(name = "animal_id"))

    private int numReports = 30;

    private int numReportsSent = 0;

    private LocalDate dateAdoption;

    private LocalDate dateLastReport;

# Animal

___Поля:___

    private Long id;
   
    private TypeAnimal typeAnimal; (@Enumerated(EnumType.STRING))

    private String name;

    private String ration;

    private String recommendation;
   
    private AnimalPhoto animalPhoto; ( @OneToOne, @JoinColumn(name = "animal_photo_id"))

# ReportAnimal

___Поля:___

    private long id;

    private LocalDate date;

    private String description;

    private int reportNumber;
  
    private ReportStatus reportStatus = ReportStatus.ON_INSPECTION; (@Enumerated(EnumType.STRING))
 
    private TamedAnimal tamedAnimal; (@ManyToOne, @JoinColumn(name = "tamed_animal_id"))

    private ReportAnimalPhoto photo; (@OneToOne)

# User

___Поля:___

    private Long id;

    private Long chatId;

    private String firstName;

    private String lastName;

    private String patronymic = "";

    private String phone;

    private boolean blocked;

    private String denialReason;

    private boolean needHelp=false;

    private BotState botState = BotState.NULL; (@Enumerated(EnumType.STRING))

# Volunteer

___Поля:___

    private Long id;

    private boolean adopted = false; //принят ли волонтер. true, если да

    private String phone;
 
    private User user; ( @OneToOne, @JoinColumn(name = "user_id"))

