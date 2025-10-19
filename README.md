# TugasSesi4
var motoGP = [
  {
    circuit: "Losail",
    location: "Qatar",
    winner: {
      name: "Dovizioso",
      country: "Italy"
    }
  },
  {
    circuit: "Astonome",
    location: "Argentina",
    winner: {
      name: "Miller",
      country: "Australia"
    }
  },
  {
    circuit: "De Jerez",
    location: "Spain",
    winner: {
      name: "Vinales",
      country: "Spain"
    }
  },
  {
    circuit: "Mugello",
    location: "Italy",
    winner: {
      name: "Dovizioso",
      country: "Italy"
    }
  }
];

var result = {};

for (let i = 0; i < motoGP.length; i++) {
  let country = motoGP[i].winner.country;
  let circuit = motoGP[i].circuit;

  if (!result[country]) {
    result[country] = [];
  }

  result[country].push(circuit);
}

console.log(result);

// Data nilai siswa dari soal
let studentsScore = [
  {
    name: 'Andi',
    score: 90
  },
  {
    name: 'Rudi',
    score: 80
  },
  {
    name: 'Dira',
    score: 100
  },
];

let siswaTertinggi = studentsScore[0];

for (let i = 1; i < studentsScore.length; i++) {
 
  if (studentsScore[i].score > siswaTertinggi.score) {
    siswaTertinggi = studentsScore[i];
  }
}

console.log(`Nama: ${siswaTertinggi.name}, Nilai: ${siswaTertinggi.score}`);
